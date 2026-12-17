---
name: commit-message
description: Writes clear Git commit messages based on the actual code changes. Use when the user asks for a commit message, wants to commit changes, or asks to summarize what changed in the code.
---

# כתיבת הודעות Commit

## מתי להשתמש
כשהמשתמש מבקש הודעת commit, או סיכום של השינויים בקוד לפני שמירה ב-Git.

## שלבים
1. הרץ `git diff --staged` כדי לראות את השינויים שנבחרו.
2. אם אין שינויים כאלה, הרץ `git status` ושאל את המשתמש אילו קבצים לכלול.
3. זהה את מטרת השינוי: מה השתנה ולמה.
4. אם יש כמה שינויים שאינם קשורים זה לזה, הצע לפצל לכמה commits.
5. הצג את ההודעה למשתמש. אל תבצע commit בלי אישור מפורש.

## פורמט
```
<type>: <short summary>

<optional body: why the change was made>
```

סוגים אפשריים:
- `feat`: יכולת חדשה
- `fix`: תיקון באג
- `docs`: תיעוד
- `refactor`: שינוי מבנה בלי שינוי התנהגות
- `test`: בדיקות

## כללים
- ההודעה נכתבת באנגלית.
- שורת הכותרת עד 50 תווים, בלשון ציווי (`add`, ולא `added`), בלי נקודה בסוף.
- אין להמציא שינויים שאינם מופיעים ב-diff.
- אם ב-diff מופיעים סיסמאות או מפתחות API, הזהר את המשתמש לפני כל דבר אחר.

## דוגמה
שינוי: נוספה בדיקה שמונעת קריסה כשרשימת המשתמשים ריקה.

```
fix: handle empty user list

Prevent a crash when no users are returned.
```
