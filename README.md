# Kerollos Adel – Portfolio (static, Vercel-ready)

موقع ثابت: ملف `index.html` واحد فيه كل حاجة (الصور والتصميم والسكريبت). مفيش build ولا npm.

## الرفع على Vercel (أسرع طريقة)
1. نزّل Node.js من nodejs.org (مرة واحدة).
2. افتح Terminal جوه الفولدر ده واكتب:
   npx vercel
   (سجّل دخول، ورد على الأسئلة بـ Enter، ولما يسألك عن الـ framework اختار Other)
3. للنسخة النهائية على اللينك الرئيسي:
   npx vercel --prod

## أو عن طريق GitHub
ارفع محتوى الفولدر على repo جديد، وفي Vercel: Add New → Project → اختار الـ repo،
واختار Framework Preset = Other، وسيب Build Command و Output Directory فاضيين، واضغط Deploy.

## الخصوصية
الصفحة فيها noindex وملف robots.txt وهيدر X-Robots-Tag علشان جوجل ميأرشفهاش. ده طلب مش حماية: أي حد معاه اللينك يقدر يفتحها.
