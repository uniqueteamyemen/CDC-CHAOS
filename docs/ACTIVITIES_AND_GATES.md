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
- **Outputs**: data/registry/as_of_record.schema.json (بشرط is_imputed=false والقيود الزمنية) + validateAsOfRecord في src/stage3/stage3_gate_engine.mjs + اختبارات tests/stage3_gates.test.mjs.
- **Acceptance Gate (Pass/Fail)**: نجاح اختبار الرفض القطعي (Pass/Fail) في tests/stage3_gates.test.mjs لأي سجل ينقصه طابع زمني أو يكون فيه published_at > decision_time أو is_imputed=true.

---

## ACT-03E (Stage 3) — مواصفة قياس الهشاشة البنيوية وتآكل الاحتياطيات وجاهزية التحول (IDEA-01 Operational Gate)
- **Status**: `in_review`
- **Charter Reference**: `IDEA-01` — المرحلة 1 — جوهر الفكرة: ما هو CDC-CHAOS؟ (القدرات الثلاث)
- **Inputs**: البند IDEA-01 (القدرات الثلاث: الاستشعار وتقييم التحول) + البند ART-01 (منع القيم المخمنة).
- **Outputs**: عقد ReserveObservation في data/registry/stage3_contracts.schema.json + evaluateReserveAndReadiness في src/stage3/stage3_gate_engine.mjs + القسم 2 في docs/SOP_STAGE3.md.
- **Acceptance Gate (Pass/Fail)**: حساب erosion_ratio وتصنيف FRAGILE / STABLE / ABSTAIN_NO_EVIDENCE حتمياً من قياس حقيقي غير مستكمل ورفض أي طريقة قياس تخمينية في tests/stage3_gates.test.mjs.

---

## ACT-03B (Stage 3) — تحديد خريطة استقلال الأدلة والمخرج الثلاثي (Dependency & Canonical Output Gate)
- **Status**: `in_review`
- **Charter Reference**: `ART-03` — المرحلة 2 — فلسفة الحتمية البنيوية الثلاثية واستقلال الأدلة
- **Inputs**: البند IDEA-04 (المخرج الثلاثي) + البند ART-03 (استقلالية الأدلة والتمييز الثلاثي للغياب).
- **Outputs**: عقدا EvidenceDependencyGraph وCanonicalOutput في stage3_contracts.schema.json + evaluateEvidenceIndependenceAndOutput + القسم 3 في SOP_STAGE3.md.
- **Acceptance Gate (Pass/Fail)**: دمج المصادر المشتركة في مدخل واحد بعنقود وحيد ومنع التقارب الزائف، والامتناع الصريح عند No Evidence في tests/stage3_gates.test.mjs.

---

## ACT-03C (Stage 3) — ترجمة شروط الاقتران والزمن والحتمية إلى قواعد تشغيلية لا تقبل التأويل
- **Status**: `in_review`
- **Charter Reference**: `IDEA-03` — المرحلة 1 — نافذة الامتصاص الزمنية والتمييز عن تأخر النشر
- **Inputs**: IDEA-02 + IDEA-03 + ART-03 + مخرج الاحتياطي المقيس من ACT-03E (ReserveObservation).
- **Outputs**: عقد CouplingEvaluationInput في stage3_contracts.schema.json + evaluateCouplingAndAssimilationLag + القسم 4 في SOP_STAGE3.md.
- **Acceptance Gate (Pass/Fail)**: استبعاد الأنظمة الفورية آلياً، ورفض أي اقتران بلا تآكل احتياطي/تشغيلي بعد published_at، وتشغيل Compound Shock بالاحتياطي المقيس في tests/stage3_gates.test.mjs.

---

## ACT-03D (Stage 3) — تثبيت بروتوكول التقييم التاريخي وفصل القرارات عن النتائج (ADRs & Kill Gate)
- **Status**: `in_review`
- **Charter Reference**: `ART-04` — المرحلة 2 — حوكمة القرار والنتائج وبوابات الإغلاق (ADRs & Kill Gates)
- **Inputs**: البند ART-04 (فصل سجلات القرارات ADRs عن سجلات التشغيل Runs وبوابة التقييم أمام خط الأساس).
- **Outputs**: عقد AdrAndRunRecord في stage3_contracts.schema.json + evaluateAdrSeparationAndKillGate + القسم 5 في SOP_STAGE3.md.
- **Acceptance Gate (Pass/Fail)**: فصل adr_id عن run_id، ومنع تسرب طيّات Rolling-Origin، وتفعيل KILL_PERMANENTLY عند العجز أمام خط الأساس في tests/stage3_gates.test.mjs.

---

## ACT-04 (Stage 4) — بوابة فتح المرحلة الرابعة: مراجعة رف المحركات المؤجّلة وبدء الخطة التفصيلية للبناء
- **Status**: `unstarted`
- **Charter Reference**: `ART-04` — المرحلة 2 — حوكمة القرار والنتائج وبوابات الإغلاق (ADRs & Kill Gates)
- **Inputs**: إغلاق ACT-03A حتى ACT-03E + نجاح tests/stage3_gates.test.mjs + STAGE4_ENGINE_BACKLOG.md.
- **Outputs**: قرار ADR-0001 يحدد الجسر/المحرك الأول وهيكل التنفيذ V0 ومخطط استخراج الأرشيفات.
- **Acceptance Gate (Pass/Fail)**: نجاح اختبارات stage3_gates.test.mjs (100%) واعتماد المؤسس لإغلاق ACT-03A..E قبل السماح بأي فحص أرشيفات أو كتابة كود محرك.

