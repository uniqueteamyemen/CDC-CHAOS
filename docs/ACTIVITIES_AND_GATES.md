# CDC-CHAOS — Stage 3: Unambiguous Activities, Objectives & Gates

## ACT-01 (Stage 1) — إكمال الفكرة المتكاملة وحسم حدودها المفهومية
- **Execution Status**: `مكتمل (completed)` | **Workflow Status**: `نجح (success)` | **Completion (%)**: `100%` | **Gate Status**: `locked` | **Realization**: `100% (complete)` | **Epistemic**: `verified`
- **Executor**: المؤسس + مجلس التأسيس (الجلسات 1–3) | **Executed At**: `2026-11-29T13:25:00Z`
- **Charter Reference**: `IDEA-02` — المرحلة 1 — إسقاط "الهمسات الضعيفة" واعتماد مساري الاقتران المنضبط
- **Inputs**: الرؤية التأسيسية + مخرجات الجلسات 1–3 + نقد الهمسات والزمن من فوق.
- **Outputs**: وثيقة الفكرة المتكاملة IDEA_AND_VISION.md (IDEA-01 حتى IDEA-04) خالية من التناقضات.
- **Acceptance Gate (Pass/Fail)**: اعتماد مساري الاقتران (الهشاشة + Compound Shock Override) وشرط Consequential Assimilation Lag واستبعاد الأسواق الفورية.
- **KPIs & Measurement Scopes**:
  - نسبة تغطية البنود المفهومية (IDEA-01..04): `4/4 بنود (100%)`
  - عدد التناقضات المنطقية في الوثيقة: `0 تناقض (الحد الأقصى = 0)`
- **Execution & Measurement**: 1) صياغة القدرات الثلاث (IDEA-01). 2) إسقاط الهمسات واعتماد مساري الاقتران (IDEA-02). 3) ضبط فجوة الاستيعاب واستبعاد الأسواق الفورية (IDEA-03). 4) تثبيت المخرج الثلاثي (IDEA-04).
- **Verification Evidence**: docs/IDEA_AND_VISION.md (معتمد ومقفول)

---

## ACT-02 (Stage 2) — كتابة واعتماد الأدبيات التأسيسية الكاملة (AGENTS.md و CHARTER.md)
- **Execution Status**: `مكتمل (completed)` | **Workflow Status**: `نجح (success)` | **Completion (%)**: `100%` | **Gate Status**: `locked` | **Realization**: `100% (complete)` | **Epistemic**: `verified`
- **Executor**: المؤسس + مجلس التأسيس (الجلسات 1–7) | **Executed At**: `2026-11-30T09:06:00Z`
- **Charter Reference**: `ART-01` — المرحلة 2 — ميثاق النزاهة ومنع الاختلاق (AGENTS.md Core Law)
- **Inputs**: وثيقة الفكرة المعتمدة من ACT-01 + قواعد As-Of السبعة + الحتمية الثلاثية + ميثاق منع الاختلاق.
- **Outputs**: ملفات AGENTS.md و docs/CHARTER.md و docs/IDEA_AND_VISION.md معتمدة وملزمة.
- **Acceptance Gate (Pass/Fail)**: اتساق الأدبيات وخلوها من الخلط بين التعليمات التشغيلية والفلسفة واعتمادها رسمياً من المؤسس.
- **KPIs & Measurement Scopes**:
  - نسبة تغطية بنود الميثاق (ART-01..04): `4/4 بنود (100%)`
  - توثيق جلسات المجلس الهندسي: `7/7 جلسات موثقة حرفياً`
- **Execution & Measurement**: 1) فصل القواعد التشغيلية في AGENTS.md. 2) تثبيت بنود ART-01..04 في CHARTER.md. 3) أرشفة مخرجات المجلس السبعة حرفياً مع النقد الهندسي.
- **Verification Evidence**: AGENTS.md + docs/CHARTER.md (معتمد ومقفول)

---

## ACT-03A (Stage 3) — تحديد عقد السجل الزمني السباعي ورفض البيانات المقدّرة (As-Of & Provenance Gate)
- **Execution Status**: `مكتمل (completed)` | **Workflow Status**: `نجح (success)` | **Completion (%)**: `100%` | **Gate Status**: `in_review` | **Realization**: `100% (complete)` | **Epistemic**: `verified`
- **Executor**: GitHub Actions CI (stage3-gates-ci.yml) + مراجعة المؤسس | **Executed At**: `2026-11-30T10:35:00Z`
- **Charter Reference**: `ART-02` — المرحلة 2 — الانضباط الزمني الصارم بالطوابع السبعة (As-Of Discipline)
- **Inputs**: البند ART-01 (منع الاختلاق/الاستكمال التقديري) + البند ART-02 (الطوابع السبعة).
- **Outputs**: data/registry/as_of_record.schema.json (بشرط is_imputed=false والقيود الزمنية) + validateAsOfRecord في src/stage3/stage3_gate_engine.mjs + اختبارات tests/stage3_gates.test.mjs.
- **Acceptance Gate (Pass/Fail)**: نجاح اختبار الرفض القطعي (Pass/Fail) في tests/stage3_gates.test.mjs لأي سجل ينقصه طابع زمني أو يكون فيه published_at > decision_time أو is_imputed=true.
- **KPIs & Measurement Scopes**:
  - الحقول الإلزامية في as_of_record: `14/14 حقل إلزامي`
  - نسبة رفض الاستكمال التقديري (is_imputed=true): `100% رفض قطعي`
  - نسبة رفض التسرب الزمني (published_at > decision_time): `100% رفض قطعي`
- **Execution & Measurement**: 1) فحص مخطط as_of_record.schema.json. 2) فحص raw_sha256 (64-hex) وis_imputed === false. 3) فحص ترتيب الطوابع السبعة وشرط published_at <= decision_time عبر GitHub Actions CI.
- **Verification Evidence**: data/registry/as_of_record.schema.json + validateAsOfRecord (2/2 PASS)

---

## ACT-03E (Stage 3) — مواصفة قياس الهشاشة البنيوية وتآكل الاحتياطيات وجاهزية التحول (IDEA-01 Operational Gate)
- **Execution Status**: `مكتمل (completed)` | **Workflow Status**: `نجح (success)` | **Completion (%)**: `100%` | **Gate Status**: `in_review` | **Realization**: `100% (complete)` | **Epistemic**: `verified`
- **Executor**: GitHub Actions CI (stage3-gates-ci.yml) + مراجعة المؤسس | **Executed At**: `2026-11-30T10:35:00Z`
- **Charter Reference**: `IDEA-01` — المرحلة 1 — جوهر الفكرة: ما هو CDC-CHAOS؟ (القدرات الثلاث)
- **Inputs**: البند IDEA-01 (القدرات الثلاث: الاستشعار وتقييم التحول) + البند ART-01 (منع القيم المخمنة).
- **Outputs**: عقد ReserveObservation في data/registry/stage3_contracts.schema.json + evaluateReserveAndReadiness في src/stage3/stage3_gate_engine.mjs + القسم 2 في docs/SOP_STAGE3.md.
- **Acceptance Gate (Pass/Fail)**: حساب erosion_ratio وتصنيف FRAGILE / STABLE / ABSTAIN_NO_EVIDENCE حتمياً من قياس حقيقي غير مستكمل ورفض أي طريقة قياس تخمينية في tests/stage3_gates.test.mjs.
- **KPIs & Measurement Scopes**:
  - رفض طرق القياس التخمينية (Non-Measured): `100% رفض غير المقيس`
  - نسبة تآكل الاحتياطي (erosion_ratio): `ضمن [0.00, 1.00] مقابل fragilityThreshold`
- **Execution & Measurement**: 1) التحقق من as_of_record. 2) قبول طرق القياس المقيسة فقط (direct_gauge / audited_stock / instrumented_inventory). 3) تشغيل اختبارات التحقق في GitHub Actions CI.
- **Verification Evidence**: stage3_contracts.schema.json (ReserveObservation) + evaluateReserveAndReadiness (1/1 PASS)

---

## ACT-03B (Stage 3) — تحديد خريطة استقلال الأدلة والمخرج الثلاثي (Dependency & Canonical Output Gate)
- **Execution Status**: `مكتمل (completed)` | **Workflow Status**: `نجح (success)` | **Completion (%)**: `100%` | **Gate Status**: `in_review` | **Realization**: `100% (complete)` | **Epistemic**: `verified`
- **Executor**: GitHub Actions CI (stage3-gates-ci.yml) + مراجعة المؤسس | **Executed At**: `2026-11-30T10:35:00Z`
- **Charter Reference**: `ART-03` — المرحلة 2 — فلسفة الحتمية البنيوية الثلاثية واستقلال الأدلة
- **Inputs**: البند IDEA-04 (المخرج الثلاثي) + البند ART-03 (استقلالية الأدلة والتمييز الثلاثي للغياب).
- **Outputs**: عقدا EvidenceDependencyGraph وCanonicalOutput في stage3_contracts.schema.json + evaluateEvidenceIndependenceAndOutput + القسم 3 في SOP_STAGE3.md.
- **Acceptance Gate (Pass/Fail)**: دمج المصادر المشتركة في مدخل واحد بعنقود وحيد ومنع التقارب الزائف، والامتناع الصريح عند No Evidence في tests/stage3_gates.test.mjs.
- **KPIs & Measurement Scopes**:
  - عناقيد الأدلة المستقلة (independent_cluster_count): `>= 2 عناقيد مستقلة للاعتماد`
  - دمج المصادر ذات الجذر المشترك: `100% دمج في عنقود وحيد`
  - حالات خلط No Evidence بـ Absence: `0 حالات خلط مسموحة`
- **Execution & Measurement**: 1) فحص تسجيل upstream_root_ids لكل مصدر في EvidenceDependencyGraph. 2) دمج المصادر المشتركة في عنقود وحيد. 3) تشغيل اختبارات CanonicalOutput في GitHub Actions CI.
- **Verification Evidence**: stage3_contracts.schema.json (CanonicalOutput) + evaluateEvidenceIndependenceAndOutput (1/1 PASS)

---

## ACT-03C (Stage 3) — ترجمة شروط الاقتران والزمن والحتمية إلى قواعد تشغيلية لا تقبل التأويل
- **Execution Status**: `مكتمل (completed)` | **Workflow Status**: `نجح (success)` | **Completion (%)**: `100%` | **Gate Status**: `in_review` | **Realization**: `100% (complete)` | **Epistemic**: `verified`
- **Executor**: GitHub Actions CI (stage3-gates-ci.yml) + مراجعة المؤسس | **Executed At**: `2026-11-30T10:35:00Z`
- **Charter Reference**: `IDEA-03` — المرحلة 1 — نافذة الامتصاص الزمنية والتمييز عن تأخر النشر
- **Inputs**: IDEA-02 + IDEA-03 + ART-03 + مخرج الاحتياطي المقيس من ACT-03E (ReserveObservation).
- **Outputs**: عقد CouplingEvaluationInput في stage3_contracts.schema.json + evaluateCouplingAndAssimilationLag + القسم 4 في SOP_STAGE3.md.
- **Acceptance Gate (Pass/Fail)**: استبعاد الأنظمة الفورية آلياً، ورفض أي اقتران بلا تآكل احتياطي/تشغيلي بعد published_at، وتشغيل Compound Shock بالاحتياطي المقيس في tests/stage3_gates.test.mjs.
- **KPIs & Measurement Scopes**:
  - استبعاد الأنظمة فورية الامتصاص (INSTANT_ABSORPTION): `100% استبعاد تلقائي`
  - فجوة الاستيعاب بعد published_at: `lag > 0 مع تآكل تشغيلي موثق`
  - شرط الصدمة المركبة (Compound Shock): `مجموع الحملين > current_level`
- **Execution & Measurement**: 1) استبعاد INSTANT_ABSORPTION فوراً. 2) استدعاء مخرج ACT-03E. 3) إثبات Consequential Assimilation Lag وتشغيل البوابة عبر GitHub Actions CI.
- **Verification Evidence**: stage3_contracts.schema.json (CouplingEvaluationInput) + evaluateCouplingAndAssimilationLag (1/1 PASS)

---

## ACT-03D (Stage 3) — تثبيت بروتوكول التقييم التاريخي وفصل القرارات عن النتائج (ADRs & Kill Gate)
- **Execution Status**: `مكتمل (completed)` | **Workflow Status**: `نجح (success)` | **Completion (%)**: `100%` | **Gate Status**: `in_review` | **Realization**: `100% (complete)` | **Epistemic**: `verified`
- **Executor**: GitHub Actions CI (stage3-gates-ci.yml) + مراجعة المؤسس | **Executed At**: `2026-11-30T10:35:00Z`
- **Charter Reference**: `ART-04` — المرحلة 2 — حوكمة القرار والنتائج وبوابات الإغلاق (ADRs & Kill Gates)
- **Inputs**: البند ART-04 (فصل سجلات القرارات ADRs عن سجلات التشغيل Runs وبوابة التقييم أمام خط الأساس).
- **Outputs**: عقد AdrAndRunRecord في stage3_contracts.schema.json + evaluateAdrSeparationAndKillGate + القسم 5 في SOP_STAGE3.md.
- **Acceptance Gate (Pass/Fail)**: فصل adr_id عن run_id، ومنع تسرب طيّات Rolling-Origin، وتفعيل KILL_PERMANENTLY عند العجز أمام خط الأساس في tests/stage3_gates.test.mjs.
- **KPIs & Measurement Scopes**:
  - استقلال سجل القرار عن التشغيل (adr_id !== run_id): `100% فصل تام`
  - طيّات التقييم التاريخي (Rolling-Origin): `>= min_folds مع train_end <= eval_start`
  - التفوق على خط الأساس (mean_bss): `> kill_gate_min_bss (وإلا إغلاق نهائي)`
- **Execution & Measurement**: 1) فصل ADR-XXXX عن RUN-ID وتوثيق replay_hash. 2) فحص تسلسل الطيّات بدون تسرب. 3) مقارنة mean_bss بعتبة kill_gate_min_bss داخل GitHub Actions.
- **Verification Evidence**: stage3_contracts.schema.json (AdrAndRunRecord) + evaluateAdrSeparationAndKillGate (1/1 PASS)

---

## ACT-04 (Stage 4) — بوابة فتح المرحلة الرابعة: مراجعة رف المحركات المؤجّلة وبدء التجارب الكبيرة في GitHub Actions
- **Execution Status**: `غير متاح (unavailable)` | **Workflow Status**: `لم يُشغّل بعد (not_run)` | **Completion (%)**: `غير معبأ (بانتظار نجاح Workflow)` | **Gate Status**: `unstarted` | **Realization**: `0% (none)` | **Epistemic**: `deferred`
- **Executor**: GitHub Actions Runner (stage4-heavy-experiments.yml — التجارب والاختبارات الثقيلة) | **Executed At**: `غير متاح بعد — بانتظار قفل ACT-03A..E`
- **Charter Reference**: `ART-04` — المرحلة 2 — حوكمة القرار والنتائج وبوابات الإغلاق (ADRs & Kill Gates)
- **Inputs**: إغلاق ACT-03A حتى ACT-03E + نجاح tests/stage3_gates.test.mjs + STAGE4_ENGINE_BACKLOG.md.
- **Outputs**: قرار ADR-0001 وتشغيل جميع الاختبارات والتجارب الكبيرة حصرياً عبر .github/workflows/stage4-heavy-experiments.yml.
- **Acceptance Gate (Pass/Fail)**: نجاح اختبارات stage3_gates.test.mjs في GitHub Actions (100%) واعتماد المؤسس لإغلاق ACT-03A..E قبل تشغيل أي تجربة ثقيلة في المرحلة 4.
- **KPIs & Measurement Scopes**:
  - نجاح حزمة اختبارات المرحلة 3 في GitHub Actions: `7/7 اختبارات (100%)`
  - قفل أنشطة المرحلة 3 (ACT-03A..E): `5/5 أنشطة مقفولة من المؤسس`
- **Execution & Measurement**: 1) اعتماد قفل ACT-03A..E من المؤسس. 2) إصدار ADR-0001. 3) تشغيل التجارب الثقيلة وحزم الاختبار حصرياً عبر GitHub Actions (stage4-heavy-experiments.yml).
- **Verification Evidence**: .github/workflows/stage4-heavy-experiments.yml + STAGE4_ENGINE_BACKLOG.md

