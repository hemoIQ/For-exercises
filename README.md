# موقع نادي الأبطال

هذا المستودع يحتوي على نسخة ثابتة لموقعك. لتشغيله على GitHub Pages، اتبع الخطوات التالية:

1. افتح الطرفية داخل المجلد `f:\موقعي`.
2. أنشئ مستودعًا محليًا واعمل أول التزامات:

```bash
git init
git add .
git commit -m "Initial site"
git branch -M main
```

3. أنشئ مستودعًا جديدًا على GitHub (مثلاً: `USERNAME/REPO`) ثم اربطه وادفع التغييرات:

```bash
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main
```

4. اذهب إلى إعدادات المستودع على GitHub -> Pages، واختر `Branch: main` و`Folder: / (root)` ثم احفظ.

ملاحظات:
- ملف `index.html` في جذر المستودع هو ملف الدخول للموقع.
- إذا أردت استخدام نطاق مخصص، أضف ملف `CNAME` يحتوي اسم النطاق.
