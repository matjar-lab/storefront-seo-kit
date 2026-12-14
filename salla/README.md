# مقطع JSON-LD لقوالب سلة Twilight (Twig)

## لمن هذا المسار؟

للمطور الذي يعدّل قالب Twilight كلاسيكي مبني على Twig (مثل قالب Raed الرسمي).
**قوالب Twilight الجديدة (TanStack Start) لا تحتاج هذا المقطع** — وسوم head تُدار آلياً عبر `withHead` و`ThemeHeadContent`:
<https://docs.salla.dev/twilight/react/guide/seo-and-head>

## خطوات التركيب

1. من مجلد القالب افتح `src/views/pages/product/single.twig` (صفحة المنتج الواحد).
2. الصق محتوى `product-jsonld.twig` داخل الصفحة — جوجل يقرأ JSON-LD من أي موضع في HTML.
3. ارفع القالب على متجر تجريبي أولاً.
4. افتح صفحة أي منتج، ثم "عرض مصدر الصفحة"، وانسخ كتلة `<script type="application/ld+json">`:
   - تأكد أن JSON صالح (جرّب <https://jsonlint.com>).
   - تأكد أن السعر رقم فقط بدون رمز العملة؛ عدّل اسم الحقل إن اختلف في قالبك.
5. اختبر الرابط في أداة جوجل: <https://search.google.com/test/rich-results>

## المتغيرات المستخدمة (مؤكدة من المصادر الرسمية)

| المتغير | المصدر |
|---|---|
| `product.name`, `product.url`, `product.description` | توثيق صفحة المنتج + قالب Raed |
| `product.images[].url` | قالب Raed (`src/views/pages/product/single.twig`) |
| `product.price`, `product.sale_price`, `product.is_on_sale` | قالب Raed |
| `product.sku`, `product.brand.name` | قالب Raed |

## حدود معروفة

- `json_encode` فلتر قياسي في Twig؛ لو رفضه محرك القالب عندك، أخرج القيمة عادية مع الانتباه للاقتباس، وتحقق من صحة JSON يدوياً.
- التوفر (availability) ثابت على InStock في المقطع المبدئي؛ اربطه بحالة المخزون الفعلية إن كان قالبك يعرّضها.
- ظهور النتائج المنسقة قرار جوجل وليس مضموناً — راجع README الرئيسي.
