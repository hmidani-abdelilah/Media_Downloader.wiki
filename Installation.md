# التثبيت

يدعم Media Downloader أنظمة Windows وLinux وmacOS. يتطلب التشغيل من المصدر **Python 3.10 أو أحدث**، إضافة إلى FFmpeg للدمج والتحويل والقص والضغط. Aria2c اختياري.

## الحزم الجاهزة

راجع صفحة [Releases](https://github.com/hmidani-abdelilah/Media_Downloader/releases) للحصول على AppImage أو DEB أو RPM المتاح. على Ubuntu والتوزيعات المبنية عليه يمكن استخدام PPA:

```bash
sudo add-apt-repository ppa:kiraxq/ppa
sudo apt update
sudo apt install media-downloader
```

## Linux — المثبّت الآلي

```bash
git clone https://github.com/hmidani-abdelilah/Media_Downloader.git
cd Media_Downloader
chmod +x installer.sh
sudo ./installer.sh
```

يدعم المثبّت عائلات Debian/Ubuntu وFedora/RHEL وArch. لإلغاء التثبيت أو عرض المساعدة:

```bash
sudo ./installer.sh uninstall
sudo ./installer.sh --help
```

## Windows — المثبّت الآلي

1. ثبّت Python وتأكد من تفعيل **Add Python to PATH**.
2. نزّل المستودع أو فك ضغطه.
3. شغّل `installer-windows.bat` بالنقر المزدوج.
4. شغّل التطبيق من الاختصار، أو بواسطة `run-it.bat`.

المسار الافتراضي للتثبيت المستقر هو:

```text
%LOCALAPPDATA%\Programs\Media_Downloader
```

يمكن تثبيت FFmpeg من Windows Package Manager:

```powershell
winget install ffmpeg
```

## التشغيل من المصدر — جميع الأنظمة

```bash
git clone https://github.com/hmidani-abdelilah/Media_Downloader.git
cd Media_Downloader
python -m venv .venv
```

فعّل البيئة الافتراضية:

```bash
# Linux / macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

ثم:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
python app.py
```

> على بعض توزيعات Linux ستحتاج حزم Tk وFFmpeg من مدير حزم النظام. على macOS يمكن تثبيت FFmpeg بواسطة `brew install ffmpeg` إذا كان Homebrew متاحًا.

## التحقق

يجب أن تفتح الواجهة الرئيسية دون خطأ. إذا لم يتعرف التطبيق على FFmpeg أو Aria2c، راجع [[Troubleshooting#عدم-العثور-على-ffmpeg-أو-aria2c|استكشاف الأخطاء]](https://github.com/hmidani-abdelilah/Media_Downloader/wiki/Troubleshooting).

التالي: [[User-Guide|دليل الاستخدام]](https://github.com/hmidani-abdelilah/Media_Downloader/wiki/User%E2%80%90Guide).
