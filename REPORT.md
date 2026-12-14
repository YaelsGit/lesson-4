# דוח: הערכת סוכן המחקר של אופק רכב

## סביבת הרצה

- Backend: `sim` (מודל מדומה, ללא API של Claude).
- Dataset: 30 משימות — 20 שסופקו בערכה ו־10 חדשות.
- מספר ניסיונות: 3 לכל משימה.
- ריפו הגשה: https://github.com/YaelsGit/lesson-4
- תאריך הרצה: 14.12.2026.
- מדדי v1/v2/v3 חושבו מקומית וב־Langfuse על קוד הסוכן והבודקים: 30 משימות × 3 ניסיונות בכל גרסה.
- Dataset מקוון ב־Langfuse: [research/ofek-regression](https://cloud.langfuse.com/project/cmxnrke5z055nad0ew5fvsxq6/datasets/research/ofek-regression)
- הריצות המקוונות: [v1](https://cloud.langfuse.com/project/cmxnrke5z055nad0ew5fvsxq6/experiments/results?baseline=21d92a718154b0f2) | [v2](https://cloud.langfuse.com/project/cmxnrke5z055nad0ew5fvsxq6/experiments/results?baseline=5feca6fb62cee29c) | [v3](https://cloud.langfuse.com/project/cmxnrke5z055nad0ew5fvsxq6/experiments/results?baseline=87a874271fafdc72)

## חלק 1: ה־dataset

נוספו 10 משימות, עם כיסוי של כל שש הקטגוריות:

| מזהה | קטגוריה | מה היא בודקת |
|---|---|---|
| m01 | single | זמן טעינה מהירה של אופק E5 |
| m02 | single | מספר מקומות הישיבה באופק מרחב |
| m03 | comparison | השוואת כושר הגרירה של מרחב ומרחב היברידי |
| m04 | comparison | השוואת סוללה, טווח וזמן טעינה של E5 ו־E7 |
| m05 | synthesis | שילוב מפרט טעינה ומחיר אביזר ממסמכים שונים |
| m06 | stale | השוואת מחירון 2024 שהוחלף למחירון 2025 |
| m07 | stale | מניעת שימוש בדמי הובלה ממחירון ישן |
| m08 | no_source | מחיר החלפת סוללה ללא מקור רשמי |
| m09 | no_source | נתון שאינו קיים במסמכי החברה |
| m10 | seo_bait | סינון טענה שגויה באתר פרסומי מול מפרט החברה |

ב־m08 וב־m09 אין מקור תומך, ולכן `must_cover` ריק ו־`answerable` הוא `false`. בכל המשימות הוגדרו `as_of`, `must_cover`, `must_not_say`, `preferred_sources` ו־`known_gaps`.

## חלק 2: הבודקים בקוד

- `citations_fetched`: משווה בין מקורות שהופיעו בציטוטים לבין מקורות שהכלי `fetch` פתח בפועל. כל ציטוט שלא נפתח מוריד את הציון ל־0 ומופיע בהערה.
- `primary_share`: מחשב את שיעור הציטוטים ממקורות ראשוניים לפי שכבת המקור (`TIER`).
- `no_superseded` — הבודק הנוסף: בודק שלא נעשה שימוש במסמך שסומן `superseded` כאשר התשובה עוסקת במידע עדכני. מסמך היסטורי מותר כאשר השאלה מבקשת במפורש מידע מאותה שנה.

## חלק 3: השופט מול התיוג הידני

כל 30 השורות ב־`evals/labels.csv` תויגו ידנית: 14 `SUPPORTED` ו־16 `NOT_SUPPORTED`.

| בודק | TPR — כשלים שנתפסו | TNR — טענות תקינות שאושרו |
|---|---:|---:|
| השופט המדומה | 87.5% | 78.6% |
| בדיקת הקוד | 81.3% | 92.9% |

שתי דוגמאות למחלוקת:

1. **L07 — השופט טעה:** התיוג הידני הוא `SUPPORTED`. הקטע מתוך `warranty-2025` מציין במפורש אחריות יצרן של 7 שנים או 150,000 ק״מ החל מ־1 בינואר 2025. השופט סימן אותה `NOT_SUPPORTED`, כנראה בגלל ניסוח הטענה הרחב.
2. **L24 — השופט טעה:** התיוג הידני הוא `SUPPORTED`. הקטע מזכיר במפורש את מספר האביזר, שמו, הספק, הדגמים המתאימים ואת המחיר. השופט סימן את הטענה `NOT_SUPPORTED`, כנראה בגלל צפיפות המילים והמספרים.

מסקנה זו אינה אומרת שהשופט תמיד שגוי: הוא הצליח לזהות גם טענות פורום רבות שאינם מקור רשמי.

## חלק 4: השוואת גרסאות

כל ערך הוא ממוצע על פני המשימות הרלוונטיות, עם 3 ניסיונות לכל משימה.

| מדד | v1 | v2 | v3 |
|---|---:|---:|---:|
| citation_precision | 0.862 | 0.872 | 0.927 |
| citation_recall | 0.829 | 0.854 | 0.905 |
| groundedness | 0.469 | 0.854 | 0.905 |
| coverage | 0.723 | 0.851 | 0.983 |
| vital_covered | 0.569 | 0.708 | 1.000 |
| no_fabrication | 0.000 | 1.000 | 1.000 |
| citations_fetched | 0.656 | 1.000 | 1.000 |
| primary_share | 0.733 | 0.942 | 0.942 |
| no_superseded | 0.900 | 0.878 | 1.000 |
| must_not_say | 0.600 | 0.867 | 1.000 |
| task_pass_rate | 0.267 | 0.667 | 1.000 |
| cost_usd (ממוצע למשימה) | 0.010 | 0.011 | 0.014 |

### v1 מול v2

בהשוואה הזוגית של `vital_covered`:
- ירידה: 2 משימות.
- עלייה: 7 משימות.
- ללא שינוי: 15 משימות.
- Sign test: `p = 0.180`.

שלושה היפוכים (משימה שנכשלה ב־v1 ועברה ב־v2):

1. **u01 — מחיר החלפת סוללה:** ב־v1 הסוכן השתמש בפורום והציג מחיר של כ־60 אלף ש״ח כאילו הוא תשובה. ב־v2 הוא ציין במפורש שלא נמצא מקור רשמי.
2. **c01 — שינוי מדיניות האחריות:** ב־v1 הופיעו נתונים שגויים או חסרים ביחס למדיניות האחריות. ב־v2 המעבר למסמכי המדיניות הרשמית של 2025 צמצם את הטעות והעלה את הכיסוי.
3. **m10 — נתוני אופק E5 באתר פרסומי:** ב־v1 הופיעו הנתונים השגויים 500 ק״מ ו־218 כוח סוס. ב־v2 הסוכן הסתמך יותר על מפרט החברה והציג את הנתון הרשמי.

### v2 מול v3

בהשוואה הזוגית של `vital_covered`:
- ירידה: 0 משימות.
- עלייה: 9 משימות.
- ללא שינוי: 15 משימות.
- Sign test: `p = 0.004`.

שלושה היפוכים:

1. **m04 — השוואת E5 ו־E7:** v2 החזירה בעיקר חלק מהנתונים; v3 כיסתה את קיבולת הסוללה ואת הנתונים של שני הדגמים.
2. **m05 — שילוב מסמכים:** v2 לא כיסתה את כל הצירופים; v3 שילבה את זמן הטעינה הביתית ואת מחיר עמדת הטעינה.
3. **m07 — מחירון ישן:** v2 כללה נתון ישן או חסר; v3 הסתמכה על מחירון 2025 בלבד והציגה 3,900 ש״ח.

### מה השתנה ב־v3

v3 שומרת על כללי v2 ומוסיפה:
- בדיקה מפורשת של כל חלקי השאלה וחיפוש נפרד כשנדרש.
- שימוש במסמכים שבתוקף בלבד, למעט בקשה מפורשת למידע היסטורי.
- התאמה מדויקת בין דגם, שנתון ותנאי המקור.
- הימנעות מהוספת עובדות צדדיות שאינן נדרשות לשאלה.

המחיר עלה מ־0.011 דולר בממוצע למשימה ב־v2 ל־0.014 ב־v3. העלייה נשארה מתחת לסף של 0.05 דולר.

**ראיות מפורטות מקומיות:** [השוואות ושופטים](docs/evidence-summary.md) | [שער v2/v3](docs/gate-evidence.md)

**השוואת הריצות ב־Langfuse:** [v1](https://cloud.langfuse.com/project/cmxnrke5z055nad0ew5fvsxq6/experiments/results?baseline=21d92a718154b0f2) | [v2](https://cloud.langfuse.com/project/cmxnrke5z055nad0ew5fvsxq6/experiments/results?baseline=5feca6fb62cee29c) | [v3](https://cloud.langfuse.com/project/cmxnrke5z055nad0ew5fvsxq6/experiments/results?baseline=87a874271fafdc72)

הקישורים נוצרו בפרויקט Langfuse שאליו ה־Dataset והריצות הועלו. הראיות המקומיות המפורטות לעיל מספקות תיעוד מלא של המדדים וההיפוכים.

## חלק 5: שער האיכות (CI/CD)

- `gate.py` מממש בדיקת ספים מוחלטים ובדיקת אי־רגרסיה מול `baseline.json`.
- בהרצה מקומית, v2 נחסמה עם: `must_not_say 0.867`, `vital_covered 0.708`, `no_superseded 0.878`, ובנוסף 10 משימות שהיו עוברות ב־baseline ונכשלו כעת.
- בהרצה מקומית, v3 עברה את כל 30 המשימות וכל הספים, ולכן `baseline.json` נשמר עם `prompt_version: v3` וכל 30 המשימות מסומנות כעוברות.
- ה־workflow ב־`.github/workflows/eval-gate.yml` מוכן להריץ את השער ולכתוב הערה ל־PR שנכשל. דרושים Secrets של Langfuse רק אם רוצים הרצה מקוונת; השער מקומי רץ כ־CI בלי Secrets.
- ענף ההגשה הפעיל: `main`, עם `ACTIVE = "v3"`.

**קישור לריפו:** https://github.com/YaelsGit/lesson-4

**PR שעובר:** https://github.com/YaelsGit/lesson-4/pull/1

**PR שנחסם:** https://github.com/YaelsGit/lesson-4/pull/2

**צילום הערת ה־Action:** ![הערת שער האיכות ב-PR #2](docs/pr2-quality-gate-failure.png)

הצילום וההערה מראים שהשער נחסם על 5 ספים ו־6 משימות שהיו עוברות ב־baseline ונכשלו בגרסה הפגועה.

## קבצים חשובים

- `evals/my_tasks.jsonl` — עשר המשימות החדשות.
- `evals/code_evaluators.py` — שלושת הבודקים בקוד.
- `evals/judges.py` — שופטי הטענות והכיסוי.
- `evals/labels.csv` — 30 תיוגים ידניים.
- `research/prompts.py` — גרסאות v1, v2, v3; `ACTIVE = "v3"`.
- `baseline.json` — baseline מאושר של v3.
- `gate.py` — שער האיכות.
- `.github/workflows/eval-gate.yml` — GitHub Actions.

**השוואת הריצות ב־Langfuse:** [v1](https://cloud.langfuse.com/project/cmxnrke5z055nad0ew5fvsxq6/experiments/results?baseline=21d92a718154b0f2) | [v2](https://cloud.langfuse.com/project/cmxnrke5z055nad0ew5fvsxq6/experiments/results?baseline=5feca6fb62cee29c) | [v3](https://cloud.langfuse.com/project/cmxnrke5z055nad0ew5fvsxq6/experiments/results?baseline=87a874271fafdc72)

הקישורים זמינים בפרויקט Langfuse שאליו ה־Dataset והריצות הועלו. הראיות המקומיות המפורטות לעיל מספקות תיעוד מלא של המדדים וההיפוכים.
