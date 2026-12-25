# رفيق — نموذج أولي لدعم طلاب الكورس

تطبيق ويب عربي للموبايل، ثلاث شاشات: **الطالب** (سؤال ← إجابة مرتّبة)، **المرافق** (طابور التذاكر المحوّلة + مسودة رد جاهزة)، و**التقارير** (أكتر الأسئلة تكرارًا + اللي يتصلّح في المادة عشان السؤال ما يتكررش).

## مهم: ده إيه وده مش إيه

- نموذج أولي (prototype) لفكرة الدعم، مش منتج نهائي.
- **مش** بيستخدم Claude ولا أي موديل ذكاء اصطناعي وقت التشغيل. الإجابات من **قاعدة معرفة مكتوبة يدويًا** (34 سؤال)، والمحرك بيطبّع النص العربي (تشكيل، همزات، ة/ه، تجريد خفيف) ويطابقه بعبارات وكلمات بوزن بسيط.
- لو المطابقة ضعيفة، التطبيق بيقول إنه مش لاقي إجابة بدل ما يخمّن.
- مفيش سيرفر ولا قاعدة بيانات: كل حاجة في المتصفح.
- أرقام شاشة التقارير تجريبية، وبتزيد مع الأسئلة اللي بتتكتب في الجلسة.

## التشغيل

موقع ثابت، مفيش build ومفيش تبعيات. `index.html` (نسخة ملف واحد) بيتنشر زي ما هو على GitHub Pages أو Vercel أو أي استضافة ثابتة.

الروابط: `#/ask` للطالب، `#/queue` للمرافق، `#/owner` للتقرير.

## English

Rafiq is a mobile-first Arabic (RTL) prototype of a course support experience: structured answers from a hand-written knowledge base, escalation to a human with a draft reply, and a repeated-questions report. No model is called at runtime; matching is local text normalization plus weighted phrase matching. No backend, no dependencies.
