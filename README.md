# LAB 36 — مختبر هندسة التكييف والتبريد | HVAC & Refrigeration Engineering Lab

مختبر جامعي تفاعلي ضمن **MURTAZA ENGINEERING & TECHNOLOGY LABS** — حسابات حقيقية في المتصفح، ثنائي اللغة عربي RTL/إنجليزي، مع مساعد صابونة AI ولوحة تحكم بـ14 مؤشراً حياً.

An interactive university lab in **MURTAZA ENGINEERING & TECHNOLOGY LABS** — real in-browser calculations, bilingual Arabic RTL/English, with Sabouna AI assistant and a 14-indicator live dashboard.

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA

- 🔗 المعاينة Live preview: https://murtaza-omr.github.io/lab-hvac-refrigeration/
- 📦 المستودع Repository: https://github.com/Murtaza-omr/lab-hvac-refrigeration
- 🏛️ المنصة الموحدة Unified labs: https://murtaza-omr.github.io/murtaza-engineering-labs/
- 🌐 منصة المطور مرتضى Mortada Platform: https://murtaza-omr.github.io/

## الوحدات | Modules

1. **السيكرومترية (تقريبات موسومة)** — ضغط تشبع Magnus (فوق الماء/الجليد)، W=0.621945·pw/(P−pw)، h=1.006T+W(2501+1.86T)، نقطة ندى بعكس Magnus، بصيلة رطبة Stull (2011) التقريبية، حجم نوعي وكثافة تقريبية، رسم h مقابل T عند RH ثابتة. تحقق T ‏−40..60 وRH ‏0–100.
2. **حمل التبريد/التدفئة (مبسّط موسوم، حالة مستقرة)** — توصيل Σ(U·A)·ΔT، شمسي I·A·SHGC، شاغلون محسوس/كامن، إنارة ومعدات، تسرّب ACH محسوس/كامن (ΔW)، كلي بالكيلوواط والطن وSHR، رسم أعمدة للمكونات. ليس CLTD/RTS.
3. **دورة انضغاط البخار (نموذج عام موسوم)** — COP كارنو Te,K/(Tc,K−Te,K)، COP=ηII×كارنو، قدرة ضاغط وحرارة مكثف وEER وCOPhp، تدفق كتلي من أثر تبريد مدخل، رسم COP مقابل Tevap. التحميص/التبريد الفرعي للعرض فقط.
4. **جانب الهواء** — تدفق إمداد ṁ=Qsens/(cp·ΔT)، مجرى دائري بطريقة **السرعة المستهدفة** D=√(4V̇/πv)، Haaland وDarcy ΔP مع K مدخل، قدرة مروحة، قوانين مروحة V̇∝N وΔP∝N² وP∝N³. ⚠ مدخلات مستقلة: airQ لا ينتقل تلقائياً من حمل القسم 2، وتحذير عند اختلاف تدفق المجرى عن الإمداد المحسوب >10%.
5. **ماء مبرد/ساخن ومضخة وLMTD** — ṁ=Q/(cp·ΔT)، سرعة وReynolds وHaaland وΔP ورفع وقدرة مضخة، LMTD تيار معاكس مع فحص تقاطع حرارات، UA=Q/LMTD.
6. **الطاقة والكلفة والاسترداد البسيط** — حرارية=حمل×ساعات×LF، كهرباء=حرارية/COP، كلفة وCO₂ بعامل مدخل (الافتراضي تعليمي قابل للتعديل)، استرداد بسيط مقابل COP أساسي مع فحص لا-توفير.
7. **CSV صارم** — أعمدة `t_c,rh_pct,load_kw` (الترويسة متسامحة مع حالة الأحرف والمسافات حول الأسماء/الفواصل وعلامة BOM)، بلا اقتباس/فراغ/غير منتهٍ، نطاقات (حمل ≤1,000,000 kW) و3..5000 صف وحجم ملف مرفوع ≤2MB ورفض برقم السطر، متوسط/ذروة ودرجات-ساعة فوق أساس (كل صف ساعة) وارتباط وانحدار load=a+b·T مع R²/RMSE ورسم تشتت. العيّنة الافتراضية اصطناعية/تعليمية موسومة، مع زرّي تحميل العيّنة والمسح.

تصدير النتائج CSV/JSON منظّف من لوحة التحكم: قيم رقمية خام بلا فواصل آلاف (السالب الرقمي يبقى رقماً)، عمود وحدة لكل مؤشر وخريطة وحدات في JSON، طابع زمني واسم مختبر وعلم مصدر بيانات CSV (عيّنة اصطناعية/بيانات مستخدم)، علم valid لكل قسم، وتقيم غير منتهية → null، وتحييد حقن صيغ CSV لغير الرقمي الصرف. أقسام الهواء/الماء/الطاقة مدخلاتها مستقلة (airQ/enLoad/enCOP لا تنتقل تلقائياً) مع تحذيرات اتساق ثنائية اللغة (موازنة تياري الماء C ساخن/بارد مقابل ΔT المدخل، اختلاف تدفق المجرى عن الإمداد >10%).
**Modules (English):** 1) Labelled psychrometrics (Magnus saturation/dew point, Stull wet-bulb, W, h, specific volume, density; h–T chart at constant RH). 2) Labelled simplified steady-state cooling/heating load (conduction, solar SHGC, occupants, internal gains, infiltration ACH; kW, tons, SHR; not CLTD/RTS). 3) Generic vapour-compression cycle (Carnot COP × entered ηII, compressor power, condenser heat, EER; superheat/subcooling display-only). 4) Airside supply airflow, circular duct sizing by the target-velocity method with Haaland/Darcy, fan power and fan laws (independent inputs; >10% duct-vs-supply flow warning). 5) Chilled/hot water flow, pipe Reynolds/Haaland/ΔP/head/pump power, counterflow LMTD with temperature-cross check and UA. 6) Annual energy, cost, entered-factor CO₂ and simple payback with no-saving guard. 7) Strict CSV `t_c,rh_pct,load_kw` (header tolerates case/spaces/BOM; no quotes/empty/non-finite, ranges incl. load ≤1,000,000 kW, 3..5000 rows, ≤2MB upload, line-numbered rejection), mean/peak, degree-hours, correlation and load–temperature regression with R²/RMSE; default sample synthetic/educational. Cleaned CSV/JSON export from the dashboard (raw numeric values, per-KPI unit column and JSON units map, timestamp, lab name, CSV data-source flag).

## طريقة الاستخدام | How to use

1. افتح رابط المعاينة — لوحة التحكم والعيّنة الاصطناعية تعمل فوراً. / Open the preview — dashboard and synthetic sample work immediately.
2. غيّر أي مدخل في الأقسام السبعة؛ المؤشرات الأربعة عشر والرسوم الأربعة تتحدث فوراً، والمدخل غير الصالح يظهر خطأً ثنائي اللغة وقيمة «—» دون انهيار. / Change any input in the seven sections; the 14 indicators and four charts update instantly, and invalid input shows a bilingual error and “—” without crashing.
3. الصق CSV بالصيغة المعلنة أو ارفع ملفاً لتحليل بياناتك (تبقى على جهازك)، أو حمّل العيّنة الاصطناعية أو امسحها بالأزرار. / Paste CSV in the declared format or upload a file (data stays on your device), or load/clear the synthetic sample with the buttons.
4. صدّر النتائج CSV/JSON من اللوحة، بدّل اللغة من الزر أعلى الصفحة، واسأل صابونة AI (الكرة الحمراء) عن أي قسم — أسئلة المختبر تُجاب من بياناتك الحية. / Export CSV/JSON from the dashboard, switch language at the top, and ask Sabouna AI (red ball) about any section — lab questions are answered from your live data.

## حدود النموذج | Model limits

نماذج تعليمية مبسّطة موسومة صراحة وحدودها موثقة داخل الصفحة — **تعليمي فقط، ليس تصميم HVAC، ولا مطابقة ASHRAE أو أي كود، ولا اختيار معدات.** Magnus وStull تقريبان، والحمل حالة مستقرة (ليس CLTD/RTS)، والدورة عامة بلا وسيط تبريد حقيقي، وعامل CO₂ الافتراضي تعليمي قابل للتعديل.

Labelled simplified educational models with limits documented on the page — **educational only, not HVAC design, not ASHRAE or code compliance, and not equipment selection.** Magnus and Stull are approximations, the load is steady-state (not CLTD/RTS), the cycle is generic with no real refrigerant, and the default CO₂ factor is an editable educational value.

المراجع في `docs/REFERENCES.md` (Magnus، Stull 2011، مفاهيم ASHRAE المبسّطة الموسومة، كارنو/ηII، Haaland، قوانين المروحة).

## التواصل | Contact

Instagram: [@hd34](https://instagram.com/hd34) · Phone/WhatsApp: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المطور مرتضى / Developer Mortada** — رخصة MIT، انظر `LICENSE`.
