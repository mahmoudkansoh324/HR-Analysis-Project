 مشروع جديد: HR Analytics Dashboard على Power BI

حابب أشارككم مشروع كامل عملته لتحليل Employee Attrition — يعني ليه الموظفين بيسيبوا الشركة، وإزاي نحوّل البيانات دي لقرارات فعلية.

عن البيانات Dataset لـ 1,480 موظف، فيه تفاصيل عن الـ Department، الـ Job Role، الـ Salary، الـ Job Satisfaction، الـ Work-Life Balance، الـ Overtime، الـ Business Travel، ومدة الخدمة (Tenure) لكل موظف.

 الأدوات والـ Workflow:

Power Query لتنظيف وتجهيز البيانات (Data Cleaning & Transformation)

Data Model بعلاقات (Relationships) بين جدول البيانات الأساسي وجداول الأبعاد (Dimension Tables) زي Department وJob Role والـ Education

DAX لبناء الـ Measures (زي Attrition Rate، Avg Tenure of Leavers، Average Job Satisfaction)

Power BI لتصميم الـ Dashboard والـ Data Visualization

الـ Dashboard فيه 5 صفحات → HR Overview: نظرة عامة على القوى العاملة (Headcount، الأقسام، التوزيع الديموغرافي) → Attrition Analysis: تحليل تفصيلي لأسباب ترك العمل حسب القسم، الدور الوظيفي، والعوامل المختلفة → Job & Performance: أداء الموظفين ومستويات الرضا الوظيفي → Compensation & Satisfaction: الرواتب وعلاقتها بالرضا والاستقرار الوظيفي → Insights & Recommendations: تحويل كل التحليل لتوصيات عملية

أهم النتائج (Key Insights)  نسبة الـ Attrition الكلية 16.1% (238 موظف من أصل 1,480) — لكن مش موزعة بالتساوي خالص. 

الـ Overtime هو أكبر سبب: نسبة اللي بيسيبوا بتتضاعف 3 مرات مع اللي بيعملوا overtime (30.6% مقابل 10.4%).

 قسم الـ Sales عنده أعلى نسبة Attrition (20.7%)، وSales Representatives لوحدهم وصلوا لـ 39.3%. 

 فيه فرق حقيقي في الراتب: اللي مشيوا متوسط راتبهم $4,813 شهريًا، مقابل $6,829 لللي فضلوا. 

العلاقة مع الـ Manager الجديد مهمة — الموظفين في أول سنة مع manager جديد بيسيبوا بمعدل يقرب 3 أضعاف اللي عندهم علاقة أطول. 

 الموظفين الأصغر سنًا (18-25) بيسيبوا بمعدل 35.8%، والنسبة بتقل بشكل واضح مع زيادة العمر والخبرة. 

ضعف الـ Work-Life Balance بيقرب يضاعف الـ Attrition (30.9% مقابل 14-18%). اللي بيسافروا كتير (Frequent Business Travel) بيسيبوا بمعدل 3 أضعاف اللي مش بيسافروا (24.7% مقابل 7.9%).

التوصيات (Recommendations)

مراجعة سياسة الـ Overtime، خصوصًا في قسم الـ Sales

مراجعة الـ Pay Bands لأقل شريحة رواتب ولوظيفة Sales Representative تحديدًا

برنامج Onboarding منظم في السنة الأولى مع متابعة دورية من الـ Manager

خطط Retention مخصصة للموظفين الأصغر سنًا

مراجعة سياسات الـ Business Travel وتقليل الضغط الناتج عنها

تفعيل Stock Options للمستويات الوظيفية الأقل كأداة Retention طويلة المدى

الحاجة اللي أكدتلي المشروع ده: الـ Attrition مش مشكلة واحدة، لكنه كذا مشكلة صغيرة متخبية جوه الـ average. لما تعمل Segmentation للبيانات، القصة الحقيقية بتظهر، وساعتها بس القرارات بتبقى مبنية على data مش على انطباع.

#PowerBI #DataAnalytics #HRAnalytics #PeopleAnalytics #DataVisualization #DAX #PowerQuery #Attrition
