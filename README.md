# דניאל חיים – מעצבת גרפית

אתר תדמית סטטי (HTML, CSS ו-JavaScript בלבד), בלי בנייה ובלי תלויות.

## מבנה
- `index.html` – העמוד הראשי
- `accessibility.html`, `terms.html`, `privacy.html` – הצהרת נגישות, תנאי שימוש ומדיניות פרטיות
- `img/` – העבודות, התמונות האישיות והלוגו
- `fonts/` – הגופן של השעון הדיגיטלי
- `favicon.png`, `favicon-32.png`, `apple-touch-icon.png`, `thumb.png` – אייקונים ותמונת שיתוף

## העלאה ל-Vercel
1. מעלים את התיקייה הזו לריפו חדש בגיטהאב.
2. ב-Vercel: Add New → Project → בוחרים את הריפו → Framework Preset: Other → Deploy.
3. מחברים דומיין ב-Settings → Domains.

## אחרי שיש דומיין
- ב-`index.html` מחליפים את `content="thumb.png"` של `og:image` בכתובת מלאה, למשל `https://daniellehaim.co.il/thumb.png`, כדי שתמונת השיתוף תופיע בוואטסאפ ובפייסבוק.
- מוסיפים את האתר ל-Google Search Console ושולחים אותו לסריקה.

## הוספת חוות דעת
ב-`index.html` מחפשים `const reviews=` ומוסיפים אובייקט:
`{name:'שם הלקוח', role:'העסק', text:'מה שהלקוח כתב'}`
