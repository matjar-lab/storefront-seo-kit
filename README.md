# عدّة SEO لمتاجر سلة وزد (Storefront SEO Kit)

مقاطع كود جاهزة وقوائم مراجعة بالعربي لأصحاب المتاجر والمطورين على منصتي **سلة (Salla)** و**زد (Zid)**.

## ما الذي في هذه العدة؟

| المسار | المحتوى |
|---|---|
| `salla/` | مقطع JSON-LD لصفحة المنتج لقوالب Twilight الكلاسيكية (Twig) + شرح التركيب |
| `zid/` | مقطع JSON-LD لصفحة المنتج لقوالب زد (Jinja) + شرح التركيب |
| `checklists/` | قائمة مراجعة SEO للتاجر (بدون كود) |

## حدود مهمة — اقرأها قبل الاستخدام

- البيانات المنظمة (Schema) **لا تضمن** ظهور نتائج منسّقة (Rich Results) ولا ترتيباً أعلى في جوجل. جوجل تقرر وحدها متى تعرضها. المرجع: [إرشادات جوجل العامة للبيانات المنظمة](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data).
- المنصتان تولّدان تلقائياً أشياء كثيرة (العناوين، الوصف، Sitemap). هذه العدة تكمّل ما هو موجود، ولا تستبدله.
- جرّب أي مقطع على متجر تجريبي أولاً، وتحقق من الناتج في مصدر الصفحة ثم في [أداة اختبار النتائج المنسقة](https://search.google.com/test/rich-results).

## المصادر الرسمية التي بُنيت عليها العدة

- سلة — صفحة المنتج ومتغيراتها في قوالب Twilight: <https://docs.salla.dev/twilight-engine/single-product>
- سلة — المصدر المفتوح لقالب Raed الرسمي (مرجع أسماء المتغيرات): <https://github.com/SallaApp/theme-raed>
- سلة — التوجّه الجديد لمحرك Twilight (TanStack) الذي يعبّي وسوم head تلقائياً: <https://docs.salla.dev/twilight/react/guide/seo-and-head>
- زد — توثيق تطوير القوالب: <https://docs.zid.sa/theme-development>
- زد — متغيرات صفحة المنتج (product.jinja): <https://docs.zid.sa/product-jinja-1914519m0>

## بدائل حسب حالتك

- **قالب سلة جديد مبني على محرك Twilight الجديد (TanStack Start):** لا تحتاج هذه المقاطع؛ وسوم head تُدار عبر `withHead` و`ThemeHeadContent` كما في توثيق سلة أعلاه.
- **لا تريد لمس الكود إطلاقاً:** استخدم `checklists/` فقط — كل خطواتها من لوحة تحكم المتجر.
- **متجرك على قالب جاهز ولا تملك تطويره:** راجع مسؤول القالب أو مجتمع المطورين قبل التعديل.

الرخصة: MIT.
