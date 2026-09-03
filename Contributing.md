# المساهمة والتطوير

## إعداد البيئة

```bash
git clone https://github.com/hmidani-abdelilah/Media_Downloader.git
cd Media_Downloader
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

أنشئ فرعًا مركزًا على تغيير واحد:

```bash
git switch -c fix/short-description
```

## قبل إرسال Pull Request

- اختبر مسارًا عاديًا للتنزيل ومسار الخطأ المتأثر بتغييرك.
- شغّل الاختبارات المتاحة:

  ```bash
  python -m unittest discover -s tests -p "test_*.py"
  ```

- لا تضف cookies أو روابط خاصة أو رموز وصول أو ملفات وسائط كبيرة.
- حدّث اللغات الثلاث عند إضافة نص جديد للواجهة: `en.json` و`ar.json` و`fr.json`.
- اجعل رسائل الخطأ قابلة للفهم ولا تمنع إلغاء المهمة.
- اشرح في Pull Request النظام الذي اختبرت عليه والنتيجة المتوقعة والفعلية.

## إضافة ميزة تنزيل

حافظ على الفصل بين الواجهة ومنطق الوسائط:

- التحقق والعرض وإدارة الحالة في `gui.py`.
- خيارات yt-dlp والقوائم والترجمة والقص في `downloader.py`.
- وظائف التحويل والضغط العامة في `convert.py`.
- اكتشاف الملفات التنفيذية في وحدات الفحص والمسارات.

راجع [[Architecture|البنية التقنية](https://github.com/hmidani-abdelilah/Media_Downloader/wiki/Architecture)] قبل تغيير دورة المهمة أو الإلغاء أو التغليف.

## البلاغات الأمنية

لا تضع بيانات جلسة أو cookies أو معلومات شخصية داخل Issue عامة. إذا اكتشفت ثغرة قد تعرض المستخدمين للخطر، تواصل مع مالك المشروع بطريقة خاصة إن أتاح المستودع قناة للإبلاغ الأمني.
