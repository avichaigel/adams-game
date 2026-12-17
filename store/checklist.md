# העלאה ל-Google Play — רשימת צעדים

## מה כבר מוכן (בתיקייה הזו)
- `listing.md` — שם, תיאור קצר ותיאור מלא (עברית + אנגלית)
- `screenshots/` — 6 צילומי מסך 1080×1920 בכל שפה
- `feature-graphic-he.png` / `feature-graphic-en.png` — תמונת באנר 1024×500
- אייקון 512×512: `../icon-512.png`
- מדיניות פרטיות: https://avichaigel.github.io/adams-game/privacy.html

## מה צריך לעשות (מבוגר)
1. **חשבון מפתח** — https://play.google.com/console (תשלום חד-פעמי $25, רק בגיר).
2. **לארוז את המשחק לאפליקציה** — https://www.pwabuilder.com → להדביק את כתובת המשחק → Android → Generate.
   מקבלים קובץ `.aab` + קובץ `assetlinks.json` (שצריך לשים בכתובת `/.well-known/assetlinks.json` של האתר).
3. **ליצור אפליקציה ב-Play Console** ולמלא:
   - קטגוריה: Games → Action
   - מחיר: חינם, בלי פרסומות, בלי רכישות בתוך האפליקציה
   - Data safety: לא נאסף שום מידע (הכול נשמר רק במכשיר)
   - Content rating: אלימות מצוירת/פנטזיה קלה (כדורי אש על מפלצות)
   - Target audience: אם בוחרים גם ילדים — חלה מדיניות Families
4. **בדיקה סגורה** — בחשבונות אישיים חדשים גוגל דורשת 12 בודקים במשך 14 יום לפני פרסום לכולם.
5. **פרסום** — Production → Create release → להעלות את ה-`.aab`.

## חסר לפני שמפרסמים
- מייל ליצירת קשר במקום `[כתובת מייל ליצירת קשר]` ב-`privacy.html`
