# CDC-CHAOS — مصفوفة التتبع ثنائية الاتجاه (المرحلة 3 — مكتملة ومختبرة)

> **الحالة:** أُغلقت جميع الفجوات التي رُصدت سابقاً في المرحلة الثالثة عبر بناء مواصفات القياس والتجسيد المادي الكامل واختبارها آلياً عبر `node --test tests/stage3_gates.test.mjs`.

---

## 1. السلسلة التسلسلية الكاملة (من المجلس حتى التنفيذ القابل للقياس)

| المصدر | الهدف | نوع الرابط (أمامي/عكسي) | حالة التجسيد المادي (0% / جزئي / مكتمل) | الوسم المعرفي |
| --- | --- | --- | --- | --- |
| مداولة المجلس 1: `[2026-11-29] Philosophy & Logic + Systems Tech` (`Compound Shock Override`) | `IDEA-02` | أمامي | مكتمل (`docs/CHARTER.md` + `docs/IDEA_AND_VISION.md`) | `[Verified]` |
| مداولة المجلس 2: `[2026-11-29] Sociology + Governance + Complex Systems` (`Consequential Assimilation Lag`) | `IDEA-03` | أمامي | مكتمل (`docs/CHARTER.md` + `docs/IDEA_AND_VISION.md`) | `[Verified]` |
| مداولة المجلس 3: `[2026-11-29] Institutional Governance` (القدرات الثلاث، الطوابع السبعة، استقلال الأدلة، المخرج الثلاثي) | `IDEA-01`، `IDEA-04`، `ART-02`، `ART-03` | أمامي | مكتمل (`docs/CHARTER.md` + `docs/IDEA_AND_VISION.md` + `AGENTS.md`) | `[Verified]` |
| مداولة المجلس 4: `[2026-11-29] Philosophy & Logic` (المبدأ المنهجي للانتقال والحتمية الفيزيائية بحدود موثقة) | `IDEA-01` + `ART-03` | أمامي | مكتمل (`docs/CHARTER.md`؛ التطبيق الخاص مجمّد في `PARKED_MEMBERS`) | `[Verified]` |
| مداولة المجلس 5: `[2026-11-29] Systems Tech` (عقد `As-Of` الأدنى وبصمات التحقق) | `ART-02` | أمامي | مكتمل (`docs/CHARTER.md` + `data/registry/as_of_record.schema.json`) | `[Verified]` |
| مداولة المجلس 6: `[2026-11-29] Sociology + Archive Expert` (رفض التقديرات `Imputations` وكشف `Shared Data Trap`) | `ART-01` + `ART-03` | أمامي | مكتمل (`docs/CHARTER.md` + `stage3_gate_engine.mjs`؛ الجسران في `PARKED_MEMBERS`) | `[Verified]` |
| مداولة المجلس 7: `[2026-11-29] Institutional Governance` (فصل `ADRs/Runs` + `Rolling-Origin` + `Kill Gate`) | `ART-04` | أمامي | مكتمل (`docs/CHARTER.md` + `stage3_contracts.schema.json` + `stage3_gate_engine.mjs`) | `[Verified]` |
| `IDEA-01`..`IDEA-04` | `ACT-01` (`locked`) | أمامي | مكتمل (`docs/IDEA_AND_VISION.md` + `docs/ACTIVITIES_AND_GATES.md`) | `[Verified]` |
| `ART-01`..`ART-04` | `ACT-02` (`locked`) | أمامي | مكتمل (`AGENTS.md` + `docs/CHARTER.md` + `docs/ACTIVITIES_AND_GATES.md`) | `[Verified]` |
| `ACT-02` ← `ART-01`، `ART-02` | `ACT-03A` (عقد السجل السباعي ورفض المقدّر) | أمامي | مكتمل (`data/registry/as_of_record.schema.json` + `validateAsOfRecord` + `docs/SOP_STAGE3.md` + `tests/stage3_gates.test.mjs`) | `[Verified]` |
| `ACT-01` ← `IDEA-01` (القدرة 1 و3) | `ACT-03E` (قياس الهشاشة وتآكل الاحتياطيات) | أمامي | مكتمل (`data/registry/stage3_contracts.schema.json` + `evaluateReserveAndReadiness` + `docs/SOP_STAGE3.md` + `tests/stage3_gates.test.mjs`) | `[Verified]` |
| `ACT-01` + `ACT-02` ← `IDEA-04`، `ART-03` | `ACT-03B` (استقلال الأدلة والمخرج الثلاثي) | أمامي | مكتمل (`data/registry/stage3_contracts.schema.json` + `evaluateEvidenceIndependenceAndOutput` + `docs/SOP_STAGE3.md` + `tests/stage3_gates.test.mjs`) | `[Verified]` |
| `ACT-01` + `ACT-02` + `ACT-03E` ← `IDEA-02`، `IDEA-03`، `ART-03` | `ACT-03C` (الاستيعاب الزمني والاقتران المنضبط) | أمامي | مكتمل (`data/registry/stage3_contracts.schema.json` + `evaluateCouplingAndAssimilationLag` + `docs/SOP_STAGE3.md` + `tests/stage3_gates.test.mjs`) | `[Verified]` |
| `ACT-02` ← `ART-04` | `ACT-03D` (فصل `ADRs/Runs` و`Rolling-Origin` و`Kill Gate`) | أمامي | مكتمل (`data/registry/stage3_contracts.schema.json` + `evaluateAdrSeparationAndKillGate` + `docs/SOP_STAGE3.md` + `tests/stage3_gates.test.mjs`) | `[Verified]` |
| `ACT-03A..E` + `STAGE4_ENGINE_BACKLOG.md` | `ACT-04` (`unstarted` — بوابة المرحلة 4) | أمامي | 0% (مجمّد وبانتظار قرار المؤسس بقفل المرحلة 3) | `[Deferred]` |

---

## 2. الفحص الأمامي (`ACT-*` → `IDEA-*` / `ART-*` — فحص `ORPHAN`)

| المصدر | الهدف | نوع الرابط (أمامي/عكسي) | حالة التجسيد المادي (0% / جزئي / مكتمل) | الوسم المعرفي |
| --- | --- | --- | --- | --- |
| `ACT-01` (`locked`) | `IDEA-01..04` (`IDEA-02`) | أمامي | مكتمل (`docs/IDEA_AND_VISION.md`) — ليس `ORPHAN` | `[Verified]` |
| `ACT-02` (`locked`) | `ART-01..04` (`ART-01`) | أمامي | مكتمل (`AGENTS.md` + `docs/CHARTER.md`) — ليس `ORPHAN` | `[Verified]` |
| `ACT-03A` | `ART-01` + `ART-02` | أمامي | مكتمل (`as_of_record.schema.json` + `validateAsOfRecord` + اختبارات PASS/FAIL) — ليس `ORPHAN` | `[Verified]` |
| `ACT-03E` | `IDEA-01` (+ يغذي `ACT-03C`) | أمامي | مكتمل (`ReserveObservation` + `evaluateReserveAndReadiness` + اختبارات PASS/ABSTAIN) — ليس `ORPHAN` | `[Verified]` |
| `ACT-03B` | `IDEA-04` + `ART-03` | أمامي | مكتمل (`EvidenceDependencyGraph` + `CanonicalOutput` + `evaluateEvidenceIndependenceAndOutput` + اختبارات PASS/ABSTAIN) — ليس `ORPHAN` | `[Verified]` |
| `ACT-03C` | `IDEA-02` + `IDEA-03` + `ART-03` | أمامي | مكتمل (`CouplingEvaluationInput` + `evaluateCouplingAndAssimilationLag` + اختبارات PASS/EXCLUDED/NO_LAG) — ليس `ORPHAN` | `[Verified]` |
| `ACT-03D` | `ART-04` | أمامي | مكتمل (`AdrAndRunRecord` + `evaluateAdrSeparationAndKillGate` + اختبارات PASS/KILL) — ليس `ORPHAN` | `[Verified]` |
| `ACT-04` (`unstarted`) | `ART-04` (بوابة `ADR-0001` لفتح المرحلة 4) | أمامي | 0% (مجمّد حتى قفل `ACT-03A..E`) — ليس `ORPHAN` | `[Deferred]` |

> **نتيجة الفحص الأمامي:** `0 ORPHAN`، وجميع أنشطة المرحلة الثالثة (`ACT-03A..E`) مجسدة مادياً بنسبة **100%** ومختبرة آلياً.

---

## 3. الفحص العكسي (`IDEA-01..04` + `ART-01..04` → `ACT-*` — فحص `UNSERVED`)

| المصدر | الهدف | نوع الرابط (أمامي/عكسي) | حالة التجسيد المادي (0% / جزئي / مكتمل) | الوسم المعرفي |
| --- | --- | --- | --- | --- |
| `IDEA-01` (القدرات الثلاث: الاستشعار، الاستدلال، تقييم التحول) | `ACT-01` + `ACT-03E` (`ReserveObservation` و`Regime Readiness`) | عكسي | مكتمل (`docs/IDEA_AND_VISION.md` + `stage3_contracts.schema.json` + `evaluateReserveAndReadiness`) — مخدوم بالكامل | `[Verified]` |
| `IDEA-02` (مسارا الاقتران: الهشاشة + `Compound Shock Override`) | `ACT-01` + `ACT-03C` (يستهلك مخرج `ACT-03E`) | عكسي | مكتمل (`evaluateCouplingAndAssimilationLag` — دون أي اعتماد دائري) | `[Verified]` |
| `IDEA-03` (`Consequential Assimilation Lag` واستبعاد الأسواق الفورية) | `ACT-01` + `ACT-03C` | عكسي | مكتمل (`evaluateCouplingAndAssimilationLag` يفرض فحص التآكل بعد `published_at` والاستبعاد الآلي) | `[Verified]` |
| `IDEA-04` (`Convergence / Divergence / Blind Spots`) | `ACT-01` + `ACT-03B` | عكسي | مكتمل (`CanonicalOutput` + `evaluateEvidenceIndependenceAndOutput`) | `[Verified]` |
| `ART-01` (منع الاختلاق ورفض القيم المستكملة تقديرياً) | `ACT-02` + `ACT-03A` + `ACT-03E` | عكسي | مكتمل (`is_imputed: false` في `as_of_record.schema.json` و`ReserveObservation` + رفض قطعي في المحرك) | `[Verified]` |
| `ART-02` (الطوابع السبعة + `vintage_id` + `raw_sha256` + `ingest_run_id`) | `ACT-02` + `ACT-03A` | عكسي | مكتمل (`as_of_record.schema.json` + `validateAsOfRecord` يفرض `published_at <= decision_time` وكل الطوابع) | `[Verified]` |
| `ART-03` (الحتمية الثلاثية واستقلال الأدلة والتمييز الثلاثي للغياب) | `ACT-02` + `ACT-03B` + `ACT-03C` | عكسي | مكتمل (`evaluateEvidenceIndependenceAndOutput` + `evaluateCouplingAndAssimilationLag`) | `[Verified]` |
| `ART-04` (فصل `ADRs/Runs` + `Rolling-Origin Holdout` + `Kill Gate`) | `ACT-02` + `ACT-03D` + `ACT-04` | عكسي | مكتمل (`AdrAndRunRecord` + `evaluateAdrSeparationAndKillGate`) | `[Verified]` |

> **نتيجة الفحص العكسي:** `0 UNSERVED` — جميع البنود الثمانية (`IDEA-01..04` و`ART-01..04`) مخدومة ومجسدة مادياً ومختبرة بالكامل في المرحلة الثالثة.

---

## 4. `PARKED_MEMBERS` (عناصر المرحلة 4 المجمّدة — ليست أنشطة غير مبررة)

المصدر: `docs/STAGE4_ENGINE_BACKLOG.md` + بوابة `ACT-04` (`unstarted`). هذه العناصر مجمّدة عمداً لحين إغلاق المراحل 1–3:

| المصدر | الهدف | نوع الرابط (أمامي/عكسي) | حالة التجسيد المادي (0% / جزئي / مكتمل) | الوسم المعرفي |
| --- | --- | --- | --- | --- |
| مداولة المجلس 4 → `SOM-BAY` (`IPC Phase 2 → 3+`) + معادلة `Q_max = S_0 + H + I_max - E - L` | `docs/STAGE4_ENGINE_BACKLOG.md` (بانتظار `ACT-04`) | أمامي (مجمّد) | 0% للتنفيذ — مجمّد عمداً حتى اعتماد `ACT-03A..E` | `[Deferred]` |
| مداولة المجلس 6 → `CHIRPS 10-day → FEWS NET` (`SOM-BAY`) | `docs/STAGE4_ENGINE_BACKLOG.md` (بانتظار `ACT-04`) | أمامي (مجمّد) | 0% للتنفيذ — مجمّد حتى فتح المرحلة 4 وإثبات التفوق فوق `ML1` | `[Deferred]` |
| مداولة المجلس 6 → `FAO Cereals → World Bank RTFP` (`Somalia`) | `docs/STAGE4_ENGINE_BACKLOG.md` (بانتظار `ACT-04`) | أمامي (مجمّد) | 0% للتنفيذ — مجمّد ومقيّد بعزل القيم الخام عن `Imputations` | `[Deferred]` |
| كتالوج المرحلة 4 → `NOAA CPC ENSO (ONI / RONI)` | `docs/STAGE4_ENGINE_BACKLOG.md` (بانتظار `ACT-04`) | أمامي (مجمّد) | 0% للتنفيذ — مرشح مستقبلي عام مجمّد | `[Deferred]` |
| كتالوج المرحلة 4 → `USGS PAGER / ComCat` | `docs/STAGE4_ENGINE_BACKLOG.md` (بانتظار `ACT-04`) | أمامي (مجمّد) | 0% للتنفيذ — مرشح مستقبلي عام مجمّد | `[Deferred]` |
| كتالوج المرحلة 4 → `Philadelphia Fed SPF & Anxious Index` | `docs/STAGE4_ENGINE_BACKLOG.md` (بانتظار `ACT-04`) | أمامي (مجمّد) | 0% للتنفيذ — مرشح مستقبلي عام مجمّد | `[Deferred]` |

---

## 5. Known Gaps (سجل إغلاق الفجوات)

**لا توجد فجوات مفتوحة في المرحلة الثالثة (`0 Open Stage-3 Gaps`):**
1. **إغلاق فجوة التجسيد المادي (`ACT-03B..D` و`ACT-03E`):** أُنتجت العقود الرسمية في `data/registry/stage3_contracts.schema.json`، ومحرك التحقق الحتمي في `src/stage3/stage3_gate_engine.mjs`، ودليل الإجراءات التنفيذي `docs/SOP_STAGE3.md`، واجتازت حزمة الاختبارات `tests/stage3_gates.test.mjs` بنجاح كامل (**7/7 PASS**).
2. **إغلاق الاعتماد الدائري في `ACT-03C` وتغطية `IDEA-01`:** أُدرج النشاط `ACT-03E` (`ReserveObservation` + `evaluateReserveAndReadiness`) لخدمة `IDEA-01` وتحديد قياس الهشاشة والاحتياطي الموثق غير المستكمل، وأصبح مدخلاً إلزامياً لـ `ACT-03C`.
3. **إغلاق ثغرتي `data/registry/as_of_record.schema.json`:** أُضيف الحقل الإلزامي `"is_imputed": { "type": "boolean", "const": false }` وتوثيق القيود الزمنية في المخطط مع فرضها الحتمي في `validateAsOfRecord` (`published_at <= decision_time` وترتيب الطوابع السبعة).
