# ORDO Workspace — صفحة الروابط (Linktree)

صفحة روابط ثابتة (Static) بملف واحد لـ **ORDO Workspace** — *Your Space, Your Flow.*

```
ordo-linktree/
├── index.html             ← الصفحة كاملة (HTML + CSS + JS)
├── menu.pdf               ← ملف المنيو (استبدله بالمنيو النهائي)
├── assets/
│   ├── bg.jpg             ← خلفية الهوية البصرية (العلامة المائية)
│   ├── logo.png           ← شعار ORDO Workspace
│   ├── slogan.png         ← السلوجن (Your Space, Your Flow.)
│   ├── favicon.png        ← أيقونة المتصفح
│   ├── og-image.jpg       ← صورة المعاينة عند مشاركة الرابط
│   └── gallery/           ← صور ألبوم المكان (space-1..4)
└── README.md
```

## التشغيل محلياً

```bash
python -m http.server 8080
```

ثم افتح `http://localhost:8080` في المتصفح.

## تخصيص البيانات والروابط

كل البيانات في كائن `CONFIG` أسفل ملف `index.html`:
- `whatsappNumber` و `whatsappDisplay`: رقم الواتساب للرابط والعرض.
- `menu`: مسار ملف المنيو (`menu.pdf`).
- `maps` و `googleReview`: رابط الموقع ورابط التقييم على خرائط جوجل.
- `instagram` و `facebook`: روابط السوشيال ميديا.
- `gallery`: قائمة صور ألبوم المكان (يمكنك استبدال الصور داخل `assets/gallery/` أو إضافة صور جديدة).
- `reviews`: آراء العملاء المعروضة في الكاروسيل مع التقييم العام `ratingScore`.

أي رابط يُترك فارغاً `""` يختفي زره من الصفحة تلقائياً.

## النشر على الدومين

المحتوى بالكامل ملفات ثابتة جاهزة للرفع على GitHub Pages أو Netlify أو Vercel أو Cloudflare Pages.
عند النشر على دومين مخصص، استبدل `YOUR-DOMAIN.com` في وسوم `canonical` و `og:url` و `og:image` أعلى ملف `index.html`.
