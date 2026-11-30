# CDC-CHAOS — Stage 3: Unambiguous Activities, Objectives & Gates

## ACT-01 (Stage 1) — إكمال الفكرة المتكاملة وحسم حدودها المفهومية
- **Status**: `locked`
- **Charter Reference**: `IDEA-02` — المرحلة 1 — إسقاط "الهمسات الضعيفة" واعتماد مساري الاقتران المنضبط
- **Inputs**: الرؤية التأسيسية + مخرجات الجلسات 1–3 + نقد الهمسات والزمن من فوق.
- **Outputs**: وثيقة الفكرة المتكاملة IDEA_AND_VISION.md (IDEA-01 حتى IDEA-04) خالية من التناقضات.
- **Acceptance Gate (Pass/Fail)**: اعتماد مساري الاقتران (الهشاشة + Compound Shock Override) وشرط Consequential Assimilation Lag واستبعاد الأسواق الفورية.

---

## ACT-02 (Stage 2) — كتابة واعتماد الأدبيات التأسيسية الكاملة (AGENTS.md و CHARTER.md)
- **Status**: `locked`
- **Charter Reference**: `ART-01` — المرحلة 2 — ميثاق النزاهة ومنع الاختلاق (AGENTS.md Core Law)
- **Inputs**: وثيقة الفكرة المعتمدة من ACT-01 + قواعد As-Of السبعة + الحتمية الثلاثية + ميثاق منع الاختلاق.
- **Outputs**: ملفات AGENTS.md و docs/CHARTER.md و docs/IDEA_AND_VISION.md معتمدة وملزمة.
- **Acceptance Gate (Pass/Fail)**: اتساق الأدبيات وخلوها من الخلط بين التعليمات التشغيلية والفلسفة واعتمادها رسمياً من المؤسس.

---

## ACT-03A (Stage 3) — تحديد عقد السجل الزمني السباعي ورفض البيانات المقدّرة (As-Of & Provenance Gate)
- **Status**: `in_review`
- **Charter Reference**: `ART-02` — المرحلة 2 — الانضباط الزمني الصارم بالطوابع السبعة (As-Of Discipline)
- **Inputs**: البند ART-01 (منع الاختلاق/الاستكمال التقديري) + البند ART-02 (الطوابع السبعة).
- **Outputs**: مواصفة مدقق حتمي (Validator Spec) يفحص الطوابع السبعة وraw_sha256 ووسم عدم الاستكمال التقديري.
- **Acceptance Gate (Pass/Fail)**: وجود اختبار رفض قطعي (Pass/Fail) يسقط أي سجل ينقصه طابع زمني أو يكون فيه published_at لاحقاً لـ decision_time أو يحمل قيماً مستكملة تقديرياً.

---

## ACT-03B (Stage 3) — تحديد خريطة استقلال الأدلة والمخرج الثلاثي (Dependency & Canonical Output Gate)
- **Status**: `in_review`
- **Charter Reference**: `ART-03` — المرحلة 2 — فلسفة الحتمية البنيوية الثلاثية واستقلال الأدلة
- **Inputs**: البند IDEA-04 (المخرج الثلاثي) + البند ART-03 (استقلالية الأدلة والتمييز الثلاثي للغياب).
- **Outputs**: مواصفة سجل تبعيات المصادر (Evidence Dependency Graph) وقالب المخرج الموحد (Convergence / Divergence / Blind Spots).
- **Acceptance Gate (Pass/Fail)**: منع احتساب مصدرين يشتركان في مدخل واحد كشهادتين مستقلتين، وفرض حالة الامتناع الصريح عند No Evidence دون خلطها بـ Absence.

---

## ACT-03C (Stage 3) — ترجمة شروط الاقتران والزمن والحتمية إلى قواعد تشغيلية لا تقبل التأويل
- **Status**: `in_review`
- **Charter Reference**: `IDEA-03` — المرحلة 1 — نافذة الامتصاص الزمنية والتمييز عن تأخر النشر
- **Inputs**: IDEA-02 (مسارا الاقتران) + IDEA-03 (فجوة الاستيعاب) + ART-03 (الحتمية الثلاثية).
- **Outputs**: مصفوفة قواعد قطعية: (1) شرط الهشاشة المسبقة، (2) قيد تفعيل Compound Shock باحتياطي مقيس، (3) شرط Consequential Assimilation Lag.
- **Acceptance Gate (Pass/Fail)**: ألا يُسمح بأي استثناء أو قيد فيزيائي يعتمد على قيم احتياطي مخمنة، وأن تُستبعد الأنظمة فورية الامتصاص بقرار آلي.

---

## ACT-03D (Stage 3) — تثبيت بروتوكول التقييم التاريخي وفصل القرارات عن النتائج (ADRs & Kill Gate)
- **Status**: `in_review`
- **Charter Reference**: `ART-04` — المرحلة 2 — حوكمة القرار والنتائج وبوابات الإغلاق (ADRs & Kill Gates)
- **Inputs**: البند ART-04 (فصل سجلات القرارات ADRs عن سجلات التشغيل Runs وبوابة التقييم أمام خط الأساس).
- **Outputs**: مواصفة بروتوكول Rolling-Origin Holdout، عقد سجل التشغيل (run_id + replay)، وبوابة الإغلاق التلقائي أمام خط الأساس.
- **Acceptance Gate (Pass/Fail)**: إلزام كل مسار مستقبلي بتحديد خط أساس بسيط وعتبة إغلاق رقمية وحد أدنى من الأحداث قبل كتابة أي سطر في محرك الربط.

---

## ACT-04 (Stage 4) — بوابة فتح المرحلة الرابعة: مراجعة رف المحركات المؤجّلة وبدء الخطة التفصيلية للبناء
- **Status**: `unstarted`
- **Charter Reference**: `ART-02` — المرحلة 2 — الانضباط الزمني الصارم بالطوابع السبعة (As-Of Discipline)
- **Inputs**: إغلاق ACT-03A حتى ACT-03D + رف الأفكار المؤجلة للمحركات (STAGE4_ENGINE_BACKLOG.md).
- **Outputs**: قرار ADR-0001 يحدد الجسر/المحرك الأول وهيكل التنفيذ V0 ومخطط استخراج الأرشيفات.
- **Acceptance Gate (Pass/Fail)**: اعتماد المؤسس لمصفوفة الأنشطة والأهداف (ACT-03A..D) أولاً قبل السماح بأي فحص أرشيفات أو كتابة كود محرك.

