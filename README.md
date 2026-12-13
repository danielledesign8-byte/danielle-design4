# דניאל חיים – מעצבת גרפית

אתר סטטי. כל התמונות, האייקונים והגופן של השעון שמורים בתוך הקבצים עצמם, כך שהאתר עובד גם בפתיחה ישירה של index.html.

## קבצים
- `index.html` – העמוד הראשי (כולל את כל העבודות והתמונות)
- `accessibility.html`, `terms.html`, `privacy.html` – הצהרת נגישות, תנאי שימוש, מדיניות פרטיות
- `thumb.png` – תמונת השיתוף (וואטסאפ, פייסבוק)
- `robots.txt` – מאפשר לגוגל לסרוק את האתר

## העלאה לגיטהאב
1. מחלצים את קובץ ה-zip.
2. בריפו חדש בגיטהאב: Add file → Upload files, וגוררים את **כל הקבצים שבתוך התיקייה** (לא את התיקייה עצמה ולא את קובץ ה-zip).
3. Commit changes.

## העלאה ל-Vercel
Add New → Project → בוחרים את הריפו → Framework Preset: Other → Deploy.

## אחרי שיש דומיין
ב-`index.html` מחליפים `content="thumb.png"` (בשורת og:image) בכתובת מלאה, למשל `https://daniellehaim.co.il/thumb.png`.
