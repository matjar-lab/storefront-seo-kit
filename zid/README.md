# مقطع JSON-LD لقوالب زد (Jinja)

## خطوات التركيب

1. من مجلد القالب افتح `templates/product.jinja` (توثيق زد يحدد مساره ومتغيراته: <https://docs.zid.sa/product-jinja-1914519m0>).
2. الصق محتوى `product-jsonld.jinja` داخل الصفحة — جوجل يقرأ JSON-LD من أي موضع في HTML.
3. عاين القالب محلياً عبر Vitrin CLI أو على متجر تجريبي.
4. افتح صفحة منتج ثم "عرض مصدر الصفحة"، وانسخ كتلة JSON-LD:
   - تأكد أن JSON صالح (<https://jsonlint.com>).
   - تأكد أن `price` رقم فقط بدون نص العملة؛ حقول زد المنسّقة (`formatted_price`) قد تتضمن "ر.س" — استبدلها بالحقل الرقمي لو كان متاحاً في قالبك.
5. اختبر الرابط في أداة جوجل: <https://search.google.com/test/rich-results>

## المتغيرات المستخدمة (موثقة رسمياً)

| المتغير | المعنى |
|---|---|
| `product.name` | اسم المنتج |
| `product.short_description` | وصف مختصر |
| `product.selected_product.formatted_price` / `formatted_sale_price` | السعر (منسّق — راجع التنبيه أعلاه) |
| `product.selected_product.in_stock` | التوفر |
| `product.selected_product.sku` | SKU |
| `product.brand.name` | العلامة التجارية |

## حدود معروفة

- فلتر `tojson` قياسي في Jinja؛ لو لم يتعرف عليه القالب استخدم الإخراج العادي وتحقق يدوياً من صحة JSON.
- حقل الوسائط `media` قد يحتوي فيديوهات وصوراً؛ راجع الناتج وأبقِ الصور فقط لو لزم.
- ظهور النتائج المنسقة قرار جوجل وليس مضموناً — راجع README الرئيسي.
