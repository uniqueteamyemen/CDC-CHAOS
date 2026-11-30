# CDC-CHAOS — Stage 4: Frozen Engine Backlog (Do Not Execute Yet)

> **Status: FROZEN / DEFERRED.** No engine implementation, bridge selection, or archive extraction may start until Stages 1–3 (`ACT-01`, `ACT-02`, `ACT-03`) are formally closed.

## 1. Proposed Implementation Skeleton (Deferred to Stage 4)
5-directory V0 layout proposed by Systems Seat:
- `docs/decisions/`, `data/{archives,ledger,registry}/`, `src/{adapters,constraints,linking,baseline}/`, `tests/`, `runs/`

## 2. Candidate Engines & Bridges Parked from Council Deliberations
### [مؤجّل للمرحلة 4] CHIRPS 10-day → FEWS NET (SOM-BAY)
- **Provider**: مقترح المجلس في الجولة الثانية (Bay, Somalia)
- **Domain**: هطول الأمطار ← تصعيد الأمن الغذائي Phase 2 → 3+ خلال 3 أشهر
- **Cadence**: كل 10 أيام / دوري
- **Revision Behavior**: نسخة أولية ثم نهائية لـ CHIRPS؛ تصنيف حالي مقابل توقعات ML1 لـ FEWS NET.
- **As-Of / Shared Data Constraint**: فخ التداخل: تستخدم FEWS NET بيانات CHIRPS؛ يلزم إثبات قيمة إضافية فوق الاستمرارية وML1.
- **Backlog Status**: مجمّد في رف المرحلة 4 — لا يُفتح قبل إغلاق المرحلة 3.

### [مؤجّل للمرحلة 4] FAO Cereals → World Bank RTFP (Somalia)
- **Provider**: مقترح المجلس في الجولة الثانية (45 سوقاً)
- **Domain**: أسعار الحبوب العالمية ← أسعار الغذاء المحلية (1–3 أشهر)
- **Cadence**: شهري
- **Revision Behavior**: يحتوي RTFP على استكمالات تقديرية للبيانات المفقودة (Imputations) ويجمع WFP وFAO.
- **As-Of / Shared Data Constraint**: مقيّد بقاعدة ART-01: مرفوض للاستخدام المباشر ما لم تُعزل القيم المرصودة الخام.
- **Backlog Status**: مجمّد في رف المرحلة 4 — لا يُفتح قبل إغلاق المرحلة 3.

### [مؤجّل للمرحلة 4] NOAA CPC ENSO (ONI / RONI)
- **Provider**: NOAA Climate Prediction Center
- **Domain**: أرشيف التذبذب المناخي والاحترار المحيطي
- **Cadence**: شهري (متوسط متحرك 3 أشهر)
- **Revision Behavior**: تخضع القراءات الأولية لمراجعات طفيفة مع اكتمال الشهرين اللاحقين.
- **As-Of / Shared Data Constraint**: تسجيل تاريخ إصدار النشرة الشهرية لا مركز النافذة.
- **Backlog Status**: مجمّد في رف المرحلة 4 — مرشح مستقبلي عام.

### [مؤجّل للمرحلة 4] USGS PAGER / ComCat
- **Provider**: U.S. Geological Survey
- **Domain**: النشاط الزلزالي وتقدير الأثر
- **Cadence**: فوري مع تحديثات متتالية
- **Revision Behavior**: تتغير التقديرات بين التنبيه الأولي والتقييم المستقر.
- **As-Of / Shared Data Constraint**: التقاط نسخة التنبيه الزمنية لتفادي التحيز الرجعي.
- **Backlog Status**: مجمّد في رف المرحلة 4 — مرشح مستقبلي عام.

### [مؤجّل للمرحلة 4] Philadelphia Fed SPF & Anxious Index
- **Provider**: Federal Reserve Bank of Philadelphia
- **Domain**: مسح المتنبئين المحترفين ومؤشر القلق الاقتصادي
- **Cadence**: ربع سنوي
- **Revision Behavior**: أرشيف Real-Time Data موثق بتاريخ الإصدار.
- **As-Of / Shared Data Constraint**: اعتماد موعد إغلاق المسح وإصداره الرسمي كطابع As-Of.
- **Backlog Status**: مجمّد في رف المرحلة 4 — مرشح مستقبلي عام.


## 3. Parked Validation & Pruning Mechanics (For Stage 4 Design Only)
- **Candidate Target Example**: `SOM-BAY` `IPC Phase 2 -> Phase 3+` (3-month horizon, polygon-level).
- **Candidate Physical Pruning Equation**: `Q_max = S_0 + H + I_max - E - L` (conditional: only apply where documented `As-Of` physical bounds exist; never estimate missing stocks).
- **Candidate Kill Gate**: Persistence Baseline + Rolling-Origin Holdout + `BSS = 1 - (BS_Bridge / BS_Baseline)` (`BSS <= 0` or `< 5` transitions => permanent closure).
