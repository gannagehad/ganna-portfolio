# ganna-portfolio

موقع بورتفوليو جنة جهاد — ملفات ستاتيك جاهزة للنشر على GitHub Pages.

## طريقة النشر

1. افتحي github.com واعملي حساب لو مفيش.
2. من فوق على اليمين: **+** ثم **New repository**.
3. اسم الريبو: **ganna-portfolio** — اختاري **Public** — ثم **Create repository**.
4. في صفحة الريبو: **Add file** ثم **Upload files**.
5. اسحبي **كل** الملفات والمجلدات اللي جوه الفولدر ده (مش الفولدر نفسه):
   `index.html`, `assets`, `fonts`, `images`, `cv.pdf`, `.nojekyll`, `README.md`
   ثم **Commit changes**.
6. من فوق في الريبو: **Settings** ثم من القايمة الشمال **Pages**.
7. تحت **Build and deployment**: اختاري **Deploy from a branch**، وخلي **Branch** = `main` و **Folder** = `/ (root)` ثم **Save**.
8. استني من دقيقة لاتنين، وبعدين اعمل refresh للصفحة. اللينك هيظهر فوق:
   `https://<اسم-حسابك>.github.io/ganna-portfolio/`

## تعديل بعد النشر

نفس الخطوة 4 و 5: **Add file** ثم **Upload files**، ارفعي الملفات المعدلة، **Commit changes**.
الصفحة بتتحدث لوحدها في خلال دقيقة.

## ملاحظات

- فولدر `.nojekyll` لازم يفضل موجود، من غيره بعض الملفات مش هتتحمل صح.
- كل اللينكات جوه الموقع نسبية، فالموقع بيشتغل سواء على `username.github.io` أو على `username.github.io/ganna-portfolio/`.
- فيه سطر واحد في `index.html` فيه `https://USERNAME.github.io/ganna-portfolio/` (ده رابط المعاينة اللي بيظهر لما حد يشارك اللينك). بدّلي `USERNAME` باسم حسابك، ولو سمّيتي الريبو باسم تاني بدّلي `ganna-portfolio` كمان.
- فورم التواصل بيبعت على إيميلك عن طريق FormSubmit. أول مرة حد يبعت، FormSubmit بيبعتلك إيميل تفعيل — لازم تدوسي عليه مرة واحدة بس.
- زرار الـCV بيفتح ملف `cv.pdf` اللي جنب `index.html`.
