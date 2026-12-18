# الروتين اليومي في السحابة (مرتين في اليوم)

| التشغيلة | الميعاد (`Africa/Cairo`) | بتعمل إيه |
|---|---|---|
| **بالليل** | `00:00` | تحلّل **كل اللي اتجمع في اليوم**، وبعدين تكتب **تقرير الصبح** (الخطوة 4) |
| **العصر** | `15:00` | تحلّل **ليدز الصبح** وأي عنصر في الطابور، **من غير تقرير** (تتخطى الخطوة 4) |

> **إزاي تعرف إنت أنهي تشغيلة؟** من نص المهمة أو اسمها أو المتغير `RUN_SLOT` (`midnight` أو `afternoon`) في إعدادات المهمة. لو مش واضح ← اعتبرها `afternoon` و**ما تبعتش تقرير**، عشان ما يطلعش تقريرين في نفس اليوم.

> **المصادقة:** المفتاح مش معاك ومش هتلاقيه في المتغيرات. Claude بيضيف ترويسة `X-AI-Routine-Key` لوحده على أي طلب لـ`{{CRM_BASE_URL}}` (سر من نوع Network secret في البيئة). ابعت الطلبات عادي بـ`curl`. لو وصلك `401` وقّف التشغيلة واكتب إن المفتاح غلط أو اتلغى. **ما تكتبش أي مفتاح في أي مكان.**
> **الروتين ده مش بيعمل `program_vs_form`.** ده بيعمله روتين FitXpert (`routine_fitxpert.md`، أو `routine_fitxpert_browser.md` لحد ما الـMCP يتسلّم).
> **ولا `payment_screenshot`:** متعطل (R4-10).

## 1. التجهيز
1. اقرا `prompts/_shared_context.md`.
2. `GET /api/ai-bridge/config`، واحتفظ بيه طول التشغيلة: الأكواد، والباقات، والموظفين، والـplaybooks، و`limits`.
3. **حد التشغيلة:** `min(40, sum(limits.maxItemsPerDayByKind ما عدا program_vs_form و payment_screenshot))`. والحد ده **لكل تشغيلة**، والـBackend بيحترم الحد اليومي لكل نوع.

## 2. الاستئجار بالأولوية
- **في دفعات:**
  ```json
  POST /api/ai-bridge/work/lease
  { "kinds": ["client_risk_conversation","lead_conversation","lost_deal","coach_conversation","renewal_candidate"], "limit": 10 }
  ```
- **كمّل استئجار** لحد ما الطابور يخلص أو توصل لحد التشغيلة.
- **مدة الإيجار 30 دقيقة.** خلّص الدفعة قبل ما تطلب اللي بعدها.

## 3. لكل عنصر
| `kind` | الـPrompt | الـSchema | `schemaVersion` |
|---|---|---|---|
| `client_risk_conversation` | `coach_conversation.md` | `coach_conversation` | `1.1` |
| `lead_conversation` | `lead_conversation.md` | `lead_conversation` | `1.1` |
| `lost_deal` | `lost_deal.md` | `lost_deal` | `1.0` |
| `coach_conversation` | `coach_conversation.md` | `coach_conversation` | `1.1` |
| `renewal_candidate` | `renewal_candidate.md` | `renewal_candidate` | `1.0` |

1. **حلّل** حسب الـPrompt، **وراجع الـJSON على الـSchema قبل الإرسال**:
   ```json
   POST /api/ai-bridge/results
   { "leaseId": "...", "workItemId": "...", "kind": "...", "schemaVersion": "<من الجدول>", "result": { }, "modelNote": "daily-midnight أو daily-afternoon" }
   ```
2. **لو رجع `warnings[]`:** سجّلها (العدد والنوع) للتقرير.
3. **لو رجع 400:** صحّح **مرة واحدة** وابعت تاني. **لو فشل تاني:**
   ```json
   POST /api/ai-bridge/work/{workItemId}/fail
   { "leaseId": "...", "reason": "..." }
   ```
4. **لو العنصر مش ممكن يتحلل** (payload فاضي، أو صورة ما بتفتحش): `fail` بسبب واضح، **ومتخترعش نتيجة**.

## 4. تقرير الصبح (**تشغيلة `00:00` بس**)
**`periodStart` / `periodEnd`:** اليوم اللي خلص (من `00:00` لـ`23:59:59` بتوقيت القاهرة، محوّلين لـUTC).

**`POST /api/ai-bridge/reports`:**
```json
{ "type": "daily", "periodStart": "...", "periodEnd": "...", "markdown": "...", "highlights": ["..."] }
```

**الـ`markdown` بالمصري البسيط، بالترتيب ده:**
1. **🚨 الخطير:** كل `risk = critical/high`، و`UNSAFE_ADVICE` / `NO_ESCALATION`. كل بند: الاسم المختصر + المشكلة + المطلوب.
2. **💰 المبيعات:** عدد الليدز اللي اتحللت، و**المكالمات اللي اكتشفت إنها اتحجزت** في التشغيلة، واللي حضر / ما حضرش، والجادين اللي **مفيش لهم مكالمة محجوزة**، وأهم 3 أخطاء متكررة (بالاسم العربي للكود)، والبيعات الضايعة وأسبابها.
3. **🏋️ الكوتشز:** العملاء اللي مزاجهم بينزل، ومشاكل أول أسبوع، ونتايج الرضا، والعملاء اللي **أولوية المكالمة الشهرية** عندهم ≥ 80.
4. **🔁 التجديدات:** المتوقع يجدد / مش هيجدد.
5. **⚙️ التشغيل:** العناصر اللي اتحللت في التشغيلة دي، واللي فشلت، واللي فضلت في الطابور ("لم يتم تحليل X عنصر لبلوغ حد التشغيلة")، وعدد التحذيرات.

**التقرير ده لصاحب العمل بس** (مصطفى). ما تبعتهوش لحد تاني.

**`highlights`:** 3–5 سطور.
