# אלבום השבלוזים 🐌

אתר האלבום המשותף של השבלוזים: מעלים תמונות מכל טלפון, והן נשמרות באלבום אחד לכולם.

- האתר: https://danihaber-il.github.io/shabluzim-album/
- האתר הוא קובץ אחד (`index.html`), בלי ספריות ובלי תלות חוץ.

## איפה התמונות נשמרות

התמונות עצמן לא נמצאות במאגר הזה (גיטהאב לא מיועד לקבצים כאלה).
הן נשמרות ב-Cloudflare Pages Functions + KV, בכתובת:

    https://shabluzim-album.pages.dev

- `POST /api/upload` — העלאת תמונה (photo, thumb, uploader, caption)
- `GET  /api/list` — רשימת התמונות
- `GET  /i/{id}` — התמונה בגודל מלא
- `GET  /t/{id}` — תמונה מוקטנת לגלריה
- `POST /api/delete` — מחיקה עם טוקן (רק מי שהעלה)

קוד השרת נמצא בפרויקט Cloudflare Pages בשם `shabluzim-album`.

## גבולות

- תמונה עד 8MB (הדפדפן מקטין אוטומטית ל-1600px לפני העלאה)
- עד 2000 תמונות / 600MB בסך הכל
