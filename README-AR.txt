الموقع جاهز للنشر على GitHub Pages — مفيش أي build أو تركيب مطلوب.

طريقة الرفع (من الكمبيوتر):
1. اعمل Repository جديد على GitHub، اسمه مثلًا: portfolio، ونوعه Public.
2. افتح الريبو → Add file → Upload files → اسحب كل اللي جوه الفولدر ده (مش الفولدر نفسه):
   index.html و assets و videos و favicon.png و .nojekyll
   ملاحظة: رفع الموقع من صفحة GitHub بياخد 100 ملف في المرة، والموقع فيه حوالي 290 ملف،
   فالأسهل ترفع بـ GitHub Desktop، أو ترفع على ٣ دفعات (لازم تحافظ على نفس مجلد assets).
3. بعد الرفع: Settings → Pages → تحت "Build and deployment" اختار Source: Deploy from a branch،
   وBranch: main و / (root)، وبعدين Save.
4. استنى دقيقة، والرابط هيبقى: https://USERNAME.github.io/portfolio/
   ولو سمّيت الريبو USERNAME.github.io هيبقى الرابط: https://USERNAME.github.io

ملاحظات:
- صفحات الأعمال بتفتح برابط فيه #/work/... (مثال: /#/work/near-fit) وده شغال عادي على GitHub Pages.
- زرار واتساب وروابط السوشيال ميديا شغالة زي ما هي.
- الفيديوهات موجودة في مجلد videos ومحتاجة تترفع مع باقي الملفات.
- لو عايز تحديث أي حاجة بعدين، ارفع الملفات الجديدة فوق القديمة.
