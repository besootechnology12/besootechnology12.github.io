# Besoo Recorde — مستودع النشر العام

هذا المستودع العام مخصص **لصفحة سياسة الخصوصية وملفات الإصدار فقط**.

## ⚠️ ما لا يُنشر هنا أبدًا
- **الكود المصدري** للتطبيق — يبقى خاصًا.
- **مفتاح التوقيع** (keystore) وكلمات مروره — لا يُرفعان إلى GitHub بأي شكل، ولا إلى أي مستودع عام أو خاص.
- أي أسرار أو مفاتيح API أو بيانات شخصية.

## بنية المستودع المقترحة
```
besoo-recorde/            (مستودع عام)
├── index.html            ← صفحة سياسة الخصوصية (GitHub Pages)
├── README.md             ← هذا الملف
└── releases/             ← ملفات إصدار عامة عند الحاجة
    └── .gitkeep
```
ملفات Google Play (أمان البيانات، الإقرارات، وصف المتجر، قائمة النشر) مرجعية داخلية في مجلد `google-play/` من حزمة النشر، ولا يلزم رفعها إلى المستودع العام.

## خطوات تفعيل GitHub Pages
1. أنشئ حساب GitHub باسم علامتك (Besoo Technology) إن لم يوجد.
2. أنشئ مستودعًا **عامًا** جديدًا، مثال: `besoo-recorde`.
3. ارفع `index.html` (و`README.md` و`releases/.gitkeep`) إلى جذر المستودع — لا ترفع المصدر أو المفتاح.
4. بريد المطور داخل `index.html`: Basselawwad36@gmail.com (Besoo Technology).
5. من المستودع: **Settings ← Pages**، واختر المصدر **Deploy from a branch**، والفرع `main` والمجلد `/ (root)`، ثم احفظ.
6. بعد دقائق يصبح الرابط جاهزًا بصيغة: `https://<اسم-الحساب>.github.io/besoo-recorde/`
7. ضع هذا الرابط في:
   - Play Console ← صفحة التطبيق ← سياسة الخصوصية.
   - داخل التطبيق في الإعدادات (قسم الخصوصية).
8. عند تعديل السياسة: عدّل `index.html` وغيّر تاريخ السريان، ثم ادفع التعديل.

## ملاحظة
لم يُنشر أي شيء بعد؛ هذه حزمة تجهيز فقط، والنشر الفعلي يتم بحساب صاحب التطبيق.

## حالة النشر المتحقق منها
- المستودع العام: https://github.com/besootechnology12/besootechnology12.github.io
- صفحة سياسة الخصوصية المنشورة: https://besootechnology12.github.io/
- نُشرت `index.html` و`README.md` و`releases/.gitkeep` عبر Contents API، وحالة بناء GitHub Pages: `built`، وتُحقق من محتوى الصفحة فعليًا في 18 ديسمبر 2026.
- حُدّثت السياسة ببيانات المطور Besoo Technology وبريده Basselawwad36@gmail.com وحالة AdMob الحالية/المستقبلية.

## تحديث 2026-12-18 — هوية مثبتة وتصميم Premium
- الاسم الرسمي **Besoo Recorde** فقط، المطور Besoo Technology، البريد Basselawwad36@gmail.com.
- فحص v3.4.4: لا AdMob/Google Mobile Ads SDK ولا INTERNET ولا تحليلات/تتبع؛ التسجيلات محلية. Data Safety الحالية: لا جمع ولا مشاركة.
- الموقع متجاوب ذهبي أسود مع زر تبديل عربي/إنجليزي وشعار رسمي مضمّن: https://besootechnology12.github.io/

## تحديث هوية 2026-12-18
- المطور: Besoo Technology — Basselawwad36@gmail.com — التطبيق: Besoo Recorde.
