# Competitive Landscape — Fuzzy Need Problem

**השאלה המנחה:** איך המתחרים מתמודדים עם הרגע שבו הקונה לא יודע מה לבקש?

---

## Fiverr (הפלטפורמה שאנחנו מעצבים עליה)

**מודל:** Buyer browsing — הקונה מחפש gig קיים ורוכש ישירות.

**מה שעובד עבור fuzzy need:**
- אין צורך לכתוב brief מאפס — הקונה "גולש" במקום לנסח
- תמונות ודוגמאות של הפרילנסר מחליפות את הצורך בשפה מקצועית
- קטגוריות ייעודיות ("Logo Design", "Brand Identity") מנחות את הניווט

**איפה זה נשבר:**
- Search bar ריק = מסך ריק של כוח. מה מקלידים? "לוגו"? "מיתוג"? "עיצוב גרפי"?
- אלפי תוצאות בלי יכולת להשוות מחירים ואיכות
- כשמוצאים פרילנסר — עדיין צריך לכתוב את דרישות הפרויקט
- הפלטפורמה לא שואלת שאלות — היא ממתינה שהקונה ידע

**הפגם המרכזי:** Fiverr פותרת את "אני לא מכיר את הפרילנסרים" — אבל לא פותרת את "אני לא יודע מה אני צריך."

---

## Upwork

**מודל:** Client-initiated — הקונה כותב job post, פרילנסרים מגישים הצעות.

**מה שמוצע עבור fuzzy need:**
- **AI Job Post Generator** — הקונה כותב משפט אחד על המטרה, ה-AI מנסח את ה-post
- שדות מובנים שמנחים: כותרת, תיאור, deliverables, רמת ניסיון
- מאגר רב מאוד, מה שמגדיל את הסיכוי למצוא מישהו

**איפה זה נשבר:**
- לכתוב job post = לדעת מה לבקש. אחרת מקבלים הצעות שגויות
- 50+ הצעות על כל פוסט → בחירה מתוך עומס עצום
- פחות visual מ-Fiverr — הקונה צריך לקרוא פרופילים ו-portfolio
- מתאים יותר לקונה שיודע מה הוא רוצה, פחות ל-first-timer

**insight:** הפתרון של Upwork ל-fuzzy need הוא להוציא את הניסוח לAI — אבל עדיין מניח שהקונה יכול לאשר את מה שהAI כתב.

---

## 99designs

**מודל:** Design contest — הקונה מגדיר את הפרויקט, מעצבים מגישים עיצובים ראשוניים.

**מה שמוצע עבור fuzzy need:**
- **Brief Wizard** — שאלון מובנה שמוביל את הקונה: סגנון, מתחרים, מה הלוגו צריך לשדר
- הקונה רואה 30-100 קונספטים שונים → הגיב על עיצוב קונקרטי קל יותר מלתאר מה שרצוי
- "בחר מה שאתה אוהב מתוך מה שקיים" מחליף את "תאר מה שאתה רוצה"

**מה זה מלמד אותנו:**
זהו הפתרון הכי קרוב ל-fuzzy need: **תן לאנשים להגיב במקום לתאר.** זה הכרה שרוב הקונים לא יודעים מה הם רוצים עד שהם רואים משהו.

**מגבלה:** יקר (מינימום ~300$), לא mobile-first, לא מתאים ל-solopreneur קטן.

---

## Contra

**מודל:** Curated portfolio marketplace — פרילנסרים מוצגים עם פורטפוליו; קונה יוזם.

**עבור fuzzy need:**
- ממשק visual — הקונה "גולש" בפרויקטים גמורים ומוצא מישהו שעושה מה שהוא רוצה
- Chat לפני הסכם — ניתן לשוחח לפני תשלום
- אין מנגנון ספציפי לעזרה בניסוח הצורך

**insight:** כמו Instagram, רק לפרילנסרים. טוב למי שיודע מה הסגנון שהוא מחפש.

---

---

## Fiverr Mira (Fiverr Pro — נבדק ישירות, דצמבר 2025)

**מה זה:** AI headhunter ל-Fiverr Pro — מוצר B2B נפרד מ-Neo של Fiverr הרגיל.

**מה היא עושה:**
- מקבלת קלט פתוח ("I'm opening a bakery next month and I need something for it")
- שואלת שאלה אחת: "What's the main thing you need help with to make the opening happen?"
- אם המשתמש עונה "you tell me" — מציגה אפשרויות בשפת תוצאות:
  - "Build a recognizable brand — logo, name, visual identity"
  - "Get found online — website or online presence"
  - "Promote the opening — launch marketing"
  - "Something else — tell me what success looks like for you"
- בונה Job Description אוטומטי בפאנל ימין תוך כדי שיחה
- שקיפות: "Worked for 26s · 9 steps"

**מה שעובד:**
- שפה של תוצאות, לא שירותים ("Build a recognizable brand" ולא "Logo Design")
- הקשר בראש מסביר מה חשוב לפתיחת עסק
- אפשרות "Something else" שפותחת מרחב פתוח

**איפה זה נשבר:**
- **Job Description Builder** בפאנל הימני — מטאפורת גיוס לעסקים, לא שפת צרכן
- שפה שגויה: "AI headhunter", "talent", "About the client" — HR terms, לא consumer terms
- **Desktop-only**: split panel של chat + document בלתי אפשרי במובייל עם יד אחת
- ה-flow הטוב (האפשרויות בשפת תוצאות) מופעל רק אם המשתמש יגיד "you tell me" — לא כברירת מחדל
- לאחר בחירת אפשרות — לא ברור מה קורה הלאה

**insight המפתח — Mira כ-multiple choice quiz:**
כשנבדקה עם "I'm opening a bakery next month and I need something for it":
- שלב 1: "What's the main thing you need help with?" → 4 אפשרויות
- שלב 2 (אחרי בחירת "Get found online"): "What would you like created?" → 4 אפשרויות נוספות (Google Business Profile, Bakery website, Social media, Local search ads), עם "Mira suggests" על אחת

**הבעיה:** האם בעל מאפייה ראשוני יודע מה ההבדל בין Google Business Profile ל-Social media launch content? Mira שמה את האחריות אצל המשתמש. היא נותנת לו שפה — אבל עדיין מחייבת אותו להחליט.

**הניגוד לפתרון שלנו:**
- Mira: multiple choice quiz → המשתמש בוחר
- הפתרון שלנו: שיחה → ה-AI ממליץ עם הסבר למה

Mira יכולה לעשות את מה שאנחנו רוצים לעשות — אבל רק כ-fallback נסתר, desktop-only, בשפת B2B, ועם אחריות ההחלטה אצל המשתמש.

---

## Thumbtack (ניתוח מחקרי, 2025-2026)

**מה זה:** פלטפורמת שירותי בית. השיקו ב-2026 חוויית AI חדשה.

**מה הם עושים:**
- מתחילים מה-**בעיה**, לא מהשירות — "תאר לי מה קורה, העלה תמונה"
- דוגמה: "תקרה דולפת" → לא "Plumbing" → AI מזהה את הצורך ומציע ספקים
- שאלות מותאמות לפי הבעיה שתוארה
- אינטגרציה עם Claude (Anthropic)

**מה מלמד אותנו:**
- Context-first בפועל: מתחיל מהמצב, לא מהקטגוריה
- רלוונטי לנו כי הם בשוק סמוך (שירותים לאנשים פרטיים, לא B2B)
- עדיין לא עוסק בחוויית מובייל one-handed

**מקור:** [Thumbtack AI experience](https://www.thumbtack.com/guide/content/a-first-look-at-our-new-ai-powered-experience)

---

## ClutchAI (ניתוח מחקרי, 2024)

**מה זה:** פלטפורמת B2B לחיבור עסקים עם ספקי שירות (סוכנויות, consulting).

**מה הם עושים:**
- Conversational matching: שאלות follow-up לסקופינג פרויקט
- מאגר של 260,000+ ספקים
- אפשרות להשתמש כ-ChatGPT plugin

**insight:**
- מאמת שהגישה של conversational matching עובדת ב-B2B
- פחות רלוונטי ל-UX מובייל, יותר רלוונטי עקרונית

**מקור:** [ClutchAI](https://clutch.co/resources/meet-clutchai-the-future-of-b2b-buying-is-here)

---

## סיכום: פער שלא נפתר

| פלטפורמה | פותרת "לא יודע מה לבקש"? | מנגנון | מובייל? |
|---|---|---|---|
| Fiverr (browse) | חלקית | גלישה ב-gigs visual | כן |
| Fiverr Mira | חלקית — כ-fallback | שיחה + Job Description Builder | לא |
| Upwork | חלקית | AI כותב את ה-brief | חלקית |
| 99designs | הכי קרוב | קונה מגיב על עיצובים | לא |
| Contra | לא | chat לפני הסכם | לא |
| Thumbtack AI | קרוב | מתחיל מהבעיה, לא הקטגוריה | בפיתוח |
| ClutchAI | B2B בלבד | conversational scoping | לא |

**ה-gap שאנחנו מתכוונים לפתור:**
כל הפלטפורמות הקיימות מניחות שהמשתמש כבר יודע שהוא צריך "talent" / שירות ספציפי / קטגוריה. Mira הגיעה הכי קרוב — אבל עדיין B2B, desktop, ורק כ-fallback.

**הפתרון שלנו:** שיחה שמתחילה מהמטרה, מנהלת progressive profiling, ומציגה 3 אנשים עם הסבר למה הם מתאימים — במובייל, one-handed, לצרכן ראשוני.
