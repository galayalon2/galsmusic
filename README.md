# Gal'smusic

אפליקציה לניהול הכספים של העסק (קובץ אחד: `index.html`).

- הנתונים נשמרים רק ב-Firebase, **אף פעם לא במאגר הזה**.
- `firestore.rules` נשמר כאן עם מילים זמניות (OWNER_EMAIL, INBOX_SECRET) ומודבק ידנית ב-Firebase Console אחרי החלפה.
- כל עוד `FIREBASE_CONFIG` ב-`index.html` הוא `null`, האפליקציה במצב הדגמה ושומרת רק במכשיר.
