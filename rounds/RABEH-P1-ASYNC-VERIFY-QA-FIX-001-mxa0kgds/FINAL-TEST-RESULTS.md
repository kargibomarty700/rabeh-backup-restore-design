# نتائج التشغيل الفعلية

مجلد التشغيل QA-P1-mx8qgvzb/site. السيرفر Vite على 127.0.0.1:47847، strictPort، وreuseExistingServer:false. Playwright شغّل Chrome بسياقات مؤقتة وملفات تنزيل معزولة. retries=0 وforbid-only. الأوامر الدقيقة في SANITIZED-LOGS/commands.txt.

|التشغيل|نجح|فشل|تخطّي|exit|
|---|---:|---:|---:|---:|
|red|0|1|0|1|
|green|5|1|0|1|
|race-final|6|0|0|0|
|p1-browser|7|0|0|0|
|p1-unit|7|0|0|0|
|safety-browser|19|0|0|0|
|safety-unit|31|0|0|0|
|vitest-full|402|0|0|0|
|playwright-full|94|0|0|0|
|tsc|—|—|0|0|
|build|—|—|0|0|

TypeScript وVite build نجحوا على المصدر النهائي. تحذيرات Vite عن Zod annotations وحجم chunks، وفي Playwright تحذير NO_COLOR. مفيش إعادة محاولة آلية. إثبات فشل red وتشخيص إخفاق harness الأول في RED-BEFORE-GREEN.md. هوية QA المستخدمة qa-source-sha256-c65c70dab9990677d218aa30d0992dc266f4067c02318e0f70bcd3ebd7470cd6.
