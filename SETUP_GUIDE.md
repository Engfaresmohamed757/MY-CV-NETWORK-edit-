# دليل إعداد المشروع - Setup Guide

## الخطوات المطلوبة لإعداد الموقع للرفع على GitHub

### 1. تنزيل فيديو الخلفية (Background Video)

**المطلوب:**
- قم بتحميل فيديو يتحدث عن الأمن السيبراني أو الشبكات
- يمكن التحميل من المواقع التالية:
  - [Pexels - Cybersecurity Videos](https://www.pexels.com/search/cybersecurity/)
  - [Pixabay - Network Videos](https://pixabay.com/videos/search/network/)

**الإجراء:**
1. حمّل فيديو بحجم مناسب (يفضل HD أو 1080p)
2. احفظ الفيديو في مجلد `videos/` باسم `background.mp4`
3. تأكد من صيغة MP4 للتوافق مع المتصفحات

### 2. إضافة صور الشهادات (Certificate Images)

**المطلوب:**
- أضف صور شهاداتك الخاصة
- يمكن استخدام صورك الشخصية أو صور عامة كبديل مؤقت

**الأسماء المطلوبة للصور:**
```
certificates/
├── computer-essentials.jpg
├── internet-email.jpg
├── networking-intro.jpg
├── ccna-intro.jpg
├── ccna-enterprise.jpg
└── ccna-switching.jpg
```

**ملاحظة:** الموقع يستخدم صور Unsplash كبديل تلقائي إذا لم تجد الصور المحلية.

### 3. تحديث الروابط الشخصية

**في ملف `index.html`، حدّث الروابط التالية:**

#### في قسم Contact Information (حوالي السطر 1054-1059):
```html
<!-- LinkedIn -->
<a href="YOUR_LINKEDIN_URL" target="_blank">LinkedIn Profile</a>

<!-- Instagram -->
<a href="YOUR_INSTAGRAM_URL" target="_blank">Instagram Profile</a>
```

#### في قسم Footer (حوالي السطر 1074-1077):
```html
<a href="YOUR_LINKEDIN_URL" target="_blank" title="LinkedIn">
<a href="YOUR_INSTAGRAM_URL" target="_blank" title="Instagram">
```

### 4. تحديث رابط GitHub

في Footer (حوالي السطر 1077):
```html
<a href="YOUR_GITHUB_PROFILE_URL" target="_blank" title="GitHub">
```

## هيكل المشروع النهائي

```
web site/
├── imge/
│   ├── 55.jpg (Cyber Security Certificate)
│   ├── 77.jpg (Career Path Certificate)
│   └── fares575700.png (Profile Image)
├── videos/
│   └── background.mp4 (Background Video)
├── certificates/
│   ├── computer-essentials.jpg
│   ├── internet-email.jpg
│   ├── networking-intro.jpg
│   ├── ccna-intro.jpg
│   ├── ccna-enterprise.jpg
│   └── ccna-switching.jpg
├── images/
│   └── (أي صور إضافية)
├── index.html
├── .gitignore
└── README.md
```

## كيفية رفع المشروع على GitHub

### 1. إنشاء مستودع جديد (Repository)

1. اذهب إلى [GitHub](https://github.com)
2. اضغط على "New repository"
3. اختر اسم مناسب (مثال: `fares-cv-website`)
4. اختر "Public" أو "Private"
5. لا تقم بتفعيل "Add README" (لأننا لدينا واحد مسبقاً)
6. اضغط "Create repository"

### 2. إعداد Git والرفع

افتح Terminal في مجلد المشروع واكتب:

```bash
# تهيئة Git
git init

# إضافة جميع الملفات
git add .

# عمل Commit
git commit -m "Initial commit: CV website with cybersecurity theme"

# إضافة Remote
git remote add origin https://github.com/YOUR_USERNAME/REPOSITORY_NAME.git

# رفع الملفات
git push -u origin main
```

### 3. تفعيل GitHub Pages (جعل الموقع نشط على الإنترنت)

1. اذهب إلى إعدادات المستودع (Settings)
2. في القائمة الجانبية، اضغط على "Pages"
3. في "Source"، اختر "main" branch
4. اضغط "Save"
5. الموقع سيكون نشطاً خلال دقائق على:
   `https://YOUR_USERNAME.github.io/REPOSITORY_NAME/`

## نصائح مهمة

### تحسين الأداء
- استخدم صور بحجم معقول (أقل من 500KB للصورة الواحدة)
- قم بضغط الفيديو لتقليل الحجم (استخدم HandBrake أو أدوات مماثلة)
- استخدم WebP للصور إذا أردت تحسين السرعة

### الأمان
- لا تضع معلومات حساسة في الكود
- تأكد من أن الجوال مذكور بشكل صحيح

### التحديثات المستقبلية
- بعد أي تعديل، رجّع التغييرات بـ:
  ```bash
  git add .
  git commit -m "وصف التعديل"
  git push
  ```

## مساعدة إضافية

إذا واجهت أي مشاكل:
- راجع ملف README.md
- تحقق من `index.html` للتأكد من صحة الروابط
- تأكد من وجود جميع الملفات المطلوبة

---

**ملاحظة:** الموقع سيعمل حتى بدون الفيديو أو بعض الصور (بسبب البدائل الموضوعة)، لكن للحصول على أفضل تجربة، أضف جميع الملفات.

