# منيو كبدة مصر

موقع ثابت (HTML/CSS/JS) — الملفات في جذر الريبو مباشرة:

- `index.html` المنيو
- `admin/index.html` لوحة التحكم (تحفظ على Google Sheet عبر Apps Script، مش على GitHub)
- `images/` الصور، `style.css`، `vercel.json`

## النشر
- **Vercel:** Import للريبو من GitHub، Framework Preset = Other، Root Directory = `./`، Build Command فاضي، Output Directory فاضي. أي push على `main` بيتنشر لوحده.
- **GitHub Pages (اختياري):** Settings ← Pages ← Branch `main` / `(root)`.

## ملاحظات
- أي تعديل من `/admin` بيظهر في الموقع بعد عمل Refresh (الموقع بيقرأ من Google Sheet).
- بعد أي تعديل في `Code.gs`: Deploy ← Manage deployments ← Edit ← New version.
