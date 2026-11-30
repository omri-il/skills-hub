---
name: create-integrated-lesson
description: בונה ב-Canvas יישומון שיעור, דף שיעור אינטראקטיבי אחד בעברית, מהקוד המוכן שבסקיל, לשיעור של 45 דקות במתמטיקה או במדעים. השתמש תמיד כשמורה מבקש "יישומון שיעור", "יישומון לשיעור", "שיעור משולב", "מערך שיעור", "שיעור שלם", "הקניה, תרגול וסיכום", "תרגול עם בדיקה עצמית", "שאלת חקר" או "כרטיס יציאה" על נושא, למשל "תבנה לי יישומון שיעור לכיתה ט' על נפח ושטח פנים של חרוט". השתמש בסקיל הזה במקום ההמחשה החזותית המובנית. בדף יש לשוניות לשלבים, הקניה עם דוגמה פתורה צעד אחר צעד, יישומון של גוף שמסתובב ונפרס (חרוט, תיבה, גליל, פירמידה או מנסרה), תרגול שבודק את עצמו עם רמז ופתרון, שאלת חקר לזוגות, כרטיס יציאה ובדיקה למורה. לא לדף עבודה להדפסה (create-math-practice) ולא למצגת (create-lesson-slides).
---

# דף שיעור משולב

**התוצר הוא דף אחד ב-Canvas: כל השיעור בתוכו.** הקניה, יישומון של גוף במרחב, תרגול עם בדיקה עצמית, שאלת חקר לזוגות וכרטיס יציאה. כל שלב בלשונית משלו, עם זמן בדקות, וכפתור "לשלב הבא". המורה מקרין אותו בכיתה, והתלמידים פותחים אותו בטלפון. בצ'אט כותבים רק 3 שורות.

**העבודה שלך קטנה: למלא את החלק `← למלא` בקוד. את כל השאר מעתיקים אות באות.** הקוד נבדק בדפדפן ובטלפון: בדיקה עצמית, רמז אחרי טעות, פתרון אחרי 2 טעויות, עברית ונוסחאות באותה שורה בסדר נכון, ו-6 יישומונים של גופים שהנוסחאות שלהם מתאימות לציור.

**אסור:**
- לכתוב מערך שיעור בצ'אט: טבלה של שלבים, שיעור כפול, 90 דקות, רשימת מטרות. הכול נכנס לדף.
- `$`, LaTeX או נוסחה מעוצבת, בדף ובצ'אט. נוסחה כותבים בטקסט רגיל: `V = π·r²·h / 3`.
- להפנות לכלי אחר: GeoGebra, Quizizz, Kahoot, דף עבודה להדפסה, דגמים מפלסטיק.
- לכתוב דף או יישומון חדש במקום השלד, או לענות בהמחשה החזותית המובנית של Gemini.
- לסיים בהצעות כמו "איך תרצה להמשיך?".

## קודם מזהים את המצב

| המצב | מה עושים |
|---|---|
| **יש נושא** ("שיעור משולב על נפח החרוט לכיתה ט'") | בונים מיד. לא שואלים. כיתה חסרה? בוחרים כיתה מתאימה וכותבים אותה ב"מה נקבע". |
| **אין נושא** ("תבנה לי מערך שיעור") | הודעה אחת, עד 2 שאלות: "1. איזה נושא ואיזו כיתה? 2. מה התלמידים צריכים לדעת לעשות בסוף השיעור?". לא כותבים קוד. אחרי התשובה בונים, ולא שואלים שוב. |
| **הנושא הוא חרוט** (נפח, שטח פנים, פריסה, קו יוצר) | `APPLET = true`. משאירים את בלוק 2 כמו שהוא. היישומון נכנס לדף אחרי ההקניה. שאלות התרגול על מידות שהתלמיד יכול לבדוק ביישומון. |
| **הנושא הוא קובייה, תיבה, גליל, פירמידה או מנסרה** | `APPLET = true`. מחליפים את בלוק 2 בבלוק של הגוף, מהחלק "גופים אחרים" למטה. כל השאר כמו בחרוט. |
| **גוף בלי בלוק** (כדור, פירמידה עם בסיס משולש, מנסרה עם בסיס אחר) **או נושא אחר** (משוואות, צפיפות, אחוזים...) | `APPLET = false`. הדף בלי יישומון. בגוף כותבים ב"מה נקבע": "יישומון מוכן יש לחרוט, לקובייה, לתיבה, לגליל, לפירמידה עם בסיס ריבועי ולמנסרה עם בסיס משולש שווה צלעות". לא כותבים יישומון חדש. |

## מה ממלאים בקוד, ורק את זה

- **`APPLET`:** `true` רק בגוף שיש לו בלוק. אחרת `false`.
- **בלוק 2:** בחרוט לא נוגעים. בגוף אחר מוחקים את כל השורות מ-`// ===== 2.` ועד לפני `// ===== 3.`, ומדביקים במקומן את הבלוק של הגוף, אות באות.
- **`UNIT`:** `'cm'` (או `'m'`). משמש רק את היישומון.
- **`TEXT.title`, `TEXT.grade`, `TEXT.goal`:** הנושא, הכיתה והמקצוע (למשל `כיתה ט' · מתמטיקה`), ומשפט אחד "מה לומדים:".
- **ההקניה (15 דקות):**
  - `opening`: שאלת פתיחה אחת שמעוררת סקרנות.
  - `teach`: 3-5 שורות: המושגים והנוסחאות, כל אחד בשורה.
  - `example`: דוגמה פתורה אחת: `title` עם הנתונים, ו-`steps` של 3-5 צעדים (הנוסחה, ההצבה, החישוב, התשובה עם יחידות).
  - `mistake`: טעות נפוצה אחת, ואיך מזהים אותה.
- **`TEXT.question`, `TEXT.options`:** שאלת ניחוש לפני שמשנים ביישומון, ו-3 תשובות (אחת נכונה, 2 תפיסות שגויות, הנכונה לא תמיד ראשונה). בלי יישומון משאירים אותן כמו שהן: הן לא מוצגות.
- **`TEXT.howto`:** איך עונים בדף. בשאלות עם מספר משאירים את המשפט על π ועל העיגול.
- **`QUESTIONS`, התרגול (15 דקות):** 4-6 שאלות, מהקל לקשה. לכל שאלה:
  - `q`: השאלה. `tip`: רמז שמראה את הדרך, לא את התשובה. `sol`: הפתרון בשורה אחת.
  - `level`: `קל`, `בינוני` או `אתגר`.
  - `fig`, רק כשיש יישומון: המידות שבשאלה, למשל `{ r: 3, h: 4 }`. המידה שמחפשים היא `'?'`. הדף מצייר ליד השאלה את הגוף הקטן עם המידות. בנושא אחר לא כותבים `fig`. המפתחות של כל גוף:
    - חרוט: `r`, `h`, `l` (קו יוצר). קובייה: `a`, `d` (אלכסון). תיבה: `a`, `b`, `c` (גובה), `d` (אלכסון).
    - גליל: `r`, `h`. פירמידה: `a` (צלע הבסיס), `h`, `s` (גובה הפאה הצדדית). מנסרה: `a` (צלע הבסיס), `h`.
  - **שאלה עם מספר:** `unit` (למשל `'cm³'`, `'°'`, `'m/s'`) ו-`ans`. **`ans` הוא חישוב ב-JavaScript מהנתונים שבשאלה**, למשל `Math.PI * 3 ** 2 * 4 / 3` או `Math.hypot(3, 4)`. לא מספר שחישבת בראש. הדף מקבל תשובה בהפרש של עד 1%, וגם `12π`.
  - **שאלה בלי מספר:** `choices` עם 3 תשובות, ו-`ans` הוא המספר של הנכונה: 0, 1 או 2. בלי `unit`.
- **`research` (10 דקות):** שאלת חקר לזוגות, בלי התשובה. שאלה טובה לא נפתרת בהצבה אחת בנוסחה: התלמידים משנים, משווים ומחפשים כלל. כשיש יישומון, הזוג בודק את התשובה ביישומון: בשלב הזה המידות פתוחות גם בלי ניחוש. **`researchAnswer`:** התשובה, ורמז לזוג שנתקע. מוצגת רק ב"בדיקה למורה".
- **`exit` (5 דקות):** 3 שאלות: חישוב, הבנה ("למה..."), ו"מה עוד לא ברור לי". לכל אחת `a`, התשובה למורה.

**עברית ונוסחאות:**
- כל טקסט בעברית בתוך backticks.
- נוסחה בטקסט רגיל: `V = π·r²·h / 3`, `l = √(r² + h²)`. הדף שומר אותה משמאל לימין בתוך המשפט.
- מילים של הנושא בכתיב הנכון. בחרוט: קו יוצר, גזרה, מעטפת, פריסה, בסיס, שטח פנים, נפח. בשאר הגופים: פאה, צלע, אלכסון, מעטפת, גובה הפאה הצדדית, בסיס.
- האותיות בטקסט ובשאלות הן האותיות של הבלוק: בתיבה `a`, `b`, `c`, בגליל `r`, `h`, בפירמידה `a`, `h`, `s`.

## מה כותבים בצ'אט: 3 שורות בלבד

1. **מה נקבע:** נושא, כיתה, 45 דקות, ומה התלמיד יודע לעשות בסוף.
2. **לפני הכיתה:** "ללחוץ על 'בדיקה למורה': לבדוק שיש ✓, לפתור שאלה אחת ביד ולהשוות, ולנסות את הדף בטלפון."
3. **לשלוח לתלמידים:** "בחשבון של בית ספר אין קישור לשיתוף ב-Canvas. הסקיל sites-student-app מסביר איך שולחים דרך Google Sites. את כרטיס היציאה אפשר להדביק גם ב-Google Forms."

## הקוד: תמיד השלד הזה

```html
<!DOCTYPE html>
<html dir="rtl" lang="he">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>שיעור משולב</title>
<style>
  [hidden] { display: none !important; }
  * { box-sizing: border-box; }
  body { margin: 0; font: 17px/1.55 system-ui, "Segoe UI", Arial, sans-serif; background: #eef2f8; color: #1d2433; }
  header { background: linear-gradient(120deg, #1e3a8a, #2563eb 55%, #0d9488); color: #fff; padding: 18px 12px 0; }
  .wrap { max-width: 760px; margin: 0 auto; }
  .top { display: flex; justify-content: space-between; align-items: flex-start; gap: 10px; flex-wrap: wrap; }
  h1 { font-size: 1.45em; margin: 0; } #goal { margin: 4px 0 0; opacity: .92; font-size: .95em; }
  .chip { display: inline-block; background: rgba(255,255,255,.18); border: 1px solid rgba(255,255,255,.35); border-radius: 99px; padding: 3px 12px; font-size: .85em; white-space: nowrap; }
  nav { display: flex; gap: 6px; overflow-x: auto; padding: 14px 0 0; scrollbar-width: none; }
  nav button { flex: 1 0 auto; min-height: 52px; border: 0; border-radius: 12px 12px 0 0; background: rgba(255,255,255,.16); color: #fff; font: inherit; font-size: .9em; padding: 4px 12px; cursor: pointer; line-height: 1.2; }
  nav button b { display: block; font-size: 1.05em; } nav button small { opacity: .8; }
  nav button.on { background: #eef2f8; color: #1e3a8a; }
  main { max-width: 760px; margin: 0 auto; padding: 14px 12px 40px; }
  h2 { font-size: 1.2em; margin: 0 0 8px; color: #1e3a8a; display: flex; align-items: center; gap: 8px; }
  h2 .n { background: #2563eb; color: #fff; border-radius: 50%; width: 30px; height: 30px; display: inline-grid; place-items: center; font-size: .85em; flex: none; }
  h3 { font-size: 1em; margin: 12px 0 6px; }
  .card { background: #fff; border-radius: 16px; padding: 16px; margin-bottom: 14px; box-shadow: 0 1px 3px rgba(20,40,90,.08); }
  .open { background: #eef4ff; border-inline-start: 5px solid #2563eb; border-radius: 10px; padding: 10px 12px; font-weight: 600; }
  #teach p { margin: 6px 0; }
  .ex { background: #f6f8fc; border-radius: 12px; padding: 4px 12px 12px; }
  #exSteps li { margin: 6px 0; padding: 6px 8px; background: #fff; border-radius: 8px; border: 1px solid #e1e7f2; }
  .mist { background: #fff6dd; border-inline-start: 5px solid #f2b705; border-radius: 10px; padding: 10px 12px; margin: 12px 0 0; }
  canvas { width: 100%; aspect-ratio: 1 / 1; max-height: 70vh; display: block; background: #0f1b2d; border-radius: 14px; touch-action: none; cursor: grab; }
  .hint { font-size: .85em; color: #5a6478; margin: 4px 0 0; }
  button { font: inherit; min-height: 44px; padding: 0 16px; border-radius: 10px; border: 1px solid #b8c2d6; background: #fff; cursor: pointer; color: inherit; }
  .main { background: #2563eb; border-color: #2563eb; color: #fff; font-weight: 600; }
  .next { display: block; margin: 4px 0 0 auto; background: #0d9488; border-color: #0d9488; color: #fff; font-weight: 600; }
  .row2 { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 8px; }
  .opt { display: block; width: 100%; text-align: start; margin: 6px 0; }
  .opt.chosen { background: #dbe7ff; border-color: #2563eb; }
  label { display: block; margin-top: 8px; }
  input[type=range] { width: 100%; accent-color: #2563eb; }
  input:disabled { opacity: .4; }
  .lock { display: block; width: 100%; text-align: start; background: #fff6dd; border-color: #f2b705; font-weight: 600; }
  .intro { background: #f6f8fc; border-inline-start: 5px solid #0d9488; } .intro p { margin: 6px 0; } .intro ol { margin: 4px 0 0; padding-inline-start: 22px; } .intro li { margin: 3px 0; }
  #toApplet, #backRes { margin-top: 10px; }
  .vals { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 8px; }
  .val { background: #f1f5fb; border-radius: 10px; padding: 8px 10px; }
  .formula { font-family: ui-monospace, Consolas, monospace; direction: ltr; unicode-bidi: isolate; text-align: right; background: #f1f5fb; border-radius: 8px; padding: 4px 10px; margin: 4px 0; }
  .ok { color: #1c7c3a; font-weight: 600; } .bad { color: #b3261e; font-weight: 600; }
  table { border-collapse: collapse; width: 100%; font-size: .9em; } td, th { border: 1px solid #d5dbe7; padding: 5px; text-align: center; } th { background: #f1f5fb; }
  .bar { height: 10px; background: #e3e8f2; border-radius: 99px; overflow: hidden; margin: 8px 0 4px; } .bar i { display: block; height: 100%; width: 0; background: linear-gradient(90deg, #0d9488, #2563eb); transition: width .4s; }
  .qa { border: 1px solid #e1e7f2; border-radius: 14px; padding: 12px; margin-top: 12px; display: flex; gap: 12px; align-items: flex-start; }
  .qa.done { border-color: #8fd1a6; background: #f3fbf5; }
  .qa .body { flex: 1; min-width: 0; } .qa .qt { font-weight: 600; }
  .fig { flex: none; width: 140px; background: #f6f8fc; border-radius: 10px; }
  .tag { display: inline-block; font-size: .75em; border-radius: 99px; padding: 1px 9px; background: #e7eefc; color: #1e3a8a; margin-inline-start: 6px; font-weight: 400; }
  .row { display: flex; gap: 8px; align-items: center; flex-wrap: wrap; margin-top: 8px; }
  .row input { font: inherit; width: 9em; min-height: 44px; padding: 0 10px; border: 1px solid #b8c2d6; border-radius: 10px; }
  .tip { background: #fff6dd; border-radius: 8px; padding: 6px 10px; margin-top: 6px; }
  #score { font-weight: 600; }
  .research { background: linear-gradient(135deg, #f0fdfa, #eef4ff); border-radius: 12px; padding: 14px; font-size: 1.05em; }
  .steps { margin: 10px 0 0; padding-inline-start: 22px; } .steps li { margin: 4px 0; }
  #exit li { margin: 10px 0; } #exit textarea { display: block; width: 100%; min-height: 64px; margin-top: 6px; font: inherit; border: 1px solid #b8c2d6; border-radius: 10px; padding: 8px; }
  .teacher { border: 2px dashed #b8c2d6; }
  bdi { display: inline-block; white-space: normal; } .nw { white-space: nowrap; } td { unicode-bidi: plaintext; } #teacher { overflow-x: auto; }
  @media (max-width: 520px) { .wide tr:first-child { display: none; } .wide tr { display: grid; grid-template-columns: 1fr 1fr; } .wide tr + tr { border-top: 3px solid #b8c2d6; } .wide td { display: flex; justify-content: space-between; gap: 6px; unicode-bidi: normal; direction: rtl; } .wide td::before { content: attr(data-h); font-weight: 600; } .wide td:last-child { grid-column: span 2; } .qa { flex-direction: column; } .fig { width: 100%; max-width: 200px; align-self: center; } nav { gap: 3px; } nav button { flex: 1 1 0; min-width: 0; font-size: .78em; padding: 4px 2px; } nav button small { display: none; } }
</style>
</head>
<body>
<header>
  <div class="wrap">
    <div class="top"><div><h1 id="title"></h1><p id="goal"></p></div><span class="chip" id="grade"></span></div>
    <nav id="nav"></nav>
  </div>
</header>
<main>
  <section class="stage" id="s1">
    <div class="card intro">
      <strong>איך עובדים עם הדף</strong>
      <p>הדף הזה לתלמידים. המורה מקרין אותו בכיתה, וכל תלמיד פותח אותו בטלפון או במחשב. עוברים על השלבים לפי הסדר, בלשוניות למעלה:</p>
      <ol id="introSteps"></ol>
    </div>
    <div class="card">
      <h2><span class="n">1</span>לומדים</h2>
      <p class="open" id="opening"></p>
      <div id="teach"></div>
    </div>
    <div class="card">
      <h2>דוגמה פתורה, צעד אחר צעד</h2>
      <div class="ex"><h3 id="exTitle"></h3><ol id="exSteps"></ol>
        <div class="row2"><button class="main" id="stepBtn">לצעד הבא</button><button id="allBtn">להראות הכול</button></div></div>
      <p class="mist" id="mistake"></p>
    </div>
  </section>

  <section class="stage" id="s2" hidden>
    <div class="card" id="predict">
      <h2><span class="n">2</span>מנסים ביישומון</h2>
      <div class="hint">קודם מנחשים, ורק אז משנים.</div>
      <p><strong id="q"></strong></p>
      <div id="opts"></div>
    </div>
    <canvas id="cv"></canvas>
    <p class="hint">לגרור את הגוף כדי לסובב אותו.</p>
    <div class="card">
      <button class="lock" id="lock">🔒 קודם לבחור ניחוש בשאלה למעלה. אחרי הניחוש אפשר לשנות את המידות.</button>
      <div id="sliders"></div>
      <label id="unfoldBox">פריסה: <bdi id="unfoldVal">0%</bdi>
        <input type="range" id="unfold" min="0" max="100" step="1" value="0" dir="ltr"></label>
    </div>
    <div class="card vals" id="vals"></div>
    <div class="card"><strong>הנוסחאות</strong><div id="formulas"></div></div>
    <div class="card" id="after" hidden>
      <p id="afterText"></p>
      <p><strong>מה ראיתם? למה זה קרה?</strong></p>
    </div>
    <button class="main" id="backRes" hidden>חזרה לשאלת החקר</button>
  </section>

  <section class="stage" id="s3" hidden>
    <div class="card">
      <h2><span class="n" id="pN">3</span>תרגול עם בדיקה עצמית</h2>
      <p class="hint" id="howto"></p>
      <div class="bar"><i id="barFill"></i></div>
      <p id="score"></p>
      <div id="practice"></div>
    </div>
  </section>

  <section class="stage" id="s4" hidden>
    <div class="card">
      <h2><span class="n" id="rN">4</span>שאלת חקר בזוגות</h2>
      <p class="research" id="research"></p>
      <ol class="steps"><li>כל אחד חושב לבד דקה אחת.</li><li id="pairStep">עובדים בזוג על מכשיר אחד: משווים ובודקים יחד, בדף או במחברת.</li><li>כותבים כלל אחד במשפט, ומסבירים למה הוא נכון.</li></ol>
      <button class="main" id="toApplet" hidden>לפתוח את היישומון ולבדוק</button>
    </div>
  </section>

  <section class="stage" id="s5" hidden>
    <div class="card">
      <h2><span class="n" id="eN">5</span>כרטיס יציאה</h2>
      <p class="hint">עונים לבד. אפשר לכתוב כאן, במחברת או בטופס שהמורה שולח.</p>
      <ol id="exit"></ol>
    </div>
    <div class="card teacher">
      <button id="teacherBtn">בדיקה למורה</button>
      <div id="teacher" hidden></div>
    </div>
  </section>
</main>
<script>
// ===== 1. התוכן  ← למלא =====
const APPLET = true;   // true רק בגוף שיש לו בלוק 2 מוכן. בכל נושא אחר: false
const UNIT = 'cm';
const TEXT = {
  title: `החרוט: נפח ושטח פנים`,
  grade: `כיתה ט' · מתמטיקה`,
  goal: `מה לומדים: איך מחשבים את הנפח ואת שטח הפנים של חרוט, ומה קורה לנפח כשמכפילים את הרדיוס.`,
  // ההקניה: שאלת פתיחה, 3-5 שורות של מושגים ונוסחאות, דוגמה פתורה צעד אחר צעד, וטעות נפוצה
  opening: `כמה חרוטי גלידה מלאים צריך כדי למלא כוס גלילית באותו רוחב ובאותו גובה?`,
  teach: [
    `r הוא רדיוס הבסיס, h הוא הגובה, ו-l הוא הקו היוצר: הקו מהקודקוד לשפת הבסיס.`,
    `r, h ו-l יוצרים משולש ישר זווית, ולכן l = √(r² + h²).`,
    `הנפח הוא שליש מנפח הגליל עם אותו בסיס ואותו גובה: V = π·r²·h / 3.`,
    `שטח הפנים הוא הבסיס ועוד המעטפת: S = π·r² + π·r·l.`,
    `בפריסה, המעטפת היא גזרה של עיגול ברדיוס l, בזווית α = 360°·r / l.`,
  ],
  example: { title: `דוגמה פתורה: חרוט עם r = 6 ס"מ ו-h = 8 ס"מ`, steps: [
    `הקו היוצר: l = √(6² + 8²) = √100 = 10 ס"מ.`,
    `הנפח: V = π·6²·8 / 3 = 96π ≈ 301.6 סמ"ק.`,
    `שטח הפנים: S = π·6² + π·6·10 = 36π + 60π = 96π ≈ 301.6 סמ"ר.`,
    `התשובה: הנפח ≈ 301.6 סמ"ק, ושטח הפנים ≈ 301.6 סמ"ר. אותו מספר, אבל יחידות שונות.`,
  ] },
  mistake: `טעות נפוצה: להציב את h במקום l בנוסחת המעטפת. בודקים: l תמיד ארוך מ-h.`,
  question: `אם מכפילים את רדיוס הבסיס פי 2 והגובה נשאר, הנפח גדל פי...`,
  options: [`פי 2`, `פי 4`, `פי 8`],
  howto: `כותבים מספר ולוחצים "לבדוק". מותר π = 3.14, ומותר לכתוב גם 12π. עיגול ל-2 ספרות אחרי הנקודה מספיק.`,
  research: `מצאו ביישומון חרוט שהגזרה שלו היא בדיוק חצי עיגול (α = 180°). מה היחס בין l ל-r? בדקו עוד 2 חרוטים כאלה. האם היחס תמיד זהה? למה?`,
  researchAnswer: `l = 2·r תמיד, כי α = 360°·r / l = 180° רק כש-l = 2·r. רמז לזוג שנתקע: לשים r = 2 ולחפש h.`,
  // כרטיס יציאה: 3 שאלות (חישוב, הבנה, ומה עוד לא ברור), ולכל אחת התשובה למורה
  exit: [
    { q: `חשבו את הנפח של חרוט עם r = 3 ו-h = 10.`, a: `V = π·9·10 / 3 = 30π ≈ 94.2 סמ"ק` },
    { q: `למה בנוסחת הנפח מחלקים ב-3?`, a: `כי 3 חרוטים ממלאים גליל עם אותו בסיס ואותו גובה` },
    { q: `מה עוד לא ברור לי בחרוט?`, a: `שאלה פתוחה. כדאי לקרוא לפני השיעור הבא` },
  ],
};
// התרגול: 4-6 שאלות, מהקל לקשה. שאלה עם מספר: ans הוא חישוב ב-JavaScript, לא מספר שחישבת בראש.
// שאלה בלי מספר: choices: [3 תשובות], ו-ans הוא המספר של הנכונה (0, 1 או 2), בלי unit
// level: `קל`, `בינוני` או `אתגר`. fig (רק כשיש יישומון): המידות שבשאלה, עם המפתחות של הגוף, למשל { r: 3, h: 4 }. מידה שמחפשים: '?'
const QUESTIONS = [
  { q: `לחרוט רדיוס בסיס 3 ס"מ וגובה 4 ס"מ. מה אורך הקו היוצר l?`, unit: 'cm', ans: Math.hypot(3, 4), level: `קל`, fig: { r: 3, h: 4, l: '?' },
    tip: `הקו היוצר הוא היתר במשולש ישר זווית עם הצלעות r ו-h. l = √(r² + h²)`, sol: `l = √(3² + 4²) = √25 = 5 ס"מ` },
  { q: `מה הנפח של אותו חרוט (r = 3, h = 4)?`, unit: 'cm³', ans: Math.PI * 3 ** 2 * 4 / 3, level: `קל`, fig: { r: 3, h: 4 },
    tip: `V = π·r²·h / 3`, sol: `V = π·9·4 / 3 = 12π ≈ 37.70 סמ"ק` },
  { q: `מה שטח הפנים של אותו חרוט?`, unit: 'cm²', ans: Math.PI * 3 ** 2 + Math.PI * 3 * 5, level: `בינוני`, fig: { r: 3, h: 4, l: 5 },
    tip: `S = π·r² + π·r·l, ו-l כבר חישבתם בשאלה 1`, sol: `S = 9π + 15π = 24π ≈ 75.40 סמ"ר` },
  { q: `מכפילים את הרדיוס ל-6 ס"מ, והגובה נשאר 4. מה הנפח החדש?`, unit: 'cm³', ans: Math.PI * 6 ** 2 * 4 / 3, level: `בינוני`, fig: { r: 6, h: 4 },
    tip: `הרדיוס בריבוע: כשהרדיוס גדל פי 2, r² גדל פי 4`, sol: `V = π·36·4 / 3 = 48π ≈ 150.80 סמ"ק, פי 4 מ-12π` },
  { q: `מה זווית הגזרה α בפריסה של החרוט עם r = 3 ו-l = 5? (במעלות)`, unit: '°', ans: 360 * 3 / 5, level: `אתגר`, fig: { r: 3, l: 5 },
    tip: `α = 360°·r / l`, sol: `α = 360·3 / 5 = 216°` },
];

// ===== 2. הגוף: חרוט. בגוף אחר מחליפים את כל בלוק 2 בבלוק של הגוף, ולא משנים בו דבר =====
const TAU = 2 * Math.PI, N = 96;
const ring = (i) => Math.PI / 2 - Math.PI + TAU * i / N;
const G = {
  name: `החרוט`,
  sliders: [{ id: 'r', label: `רדיוס הבסיס r`, min: 1, max: 5, step: 0.5, value: 2 }, { id: 'h', label: `גובה h`, min: 1, max: 8, step: 0.5, value: 4 }],
  formulas: [`l = √(r² + h²)`, `S = π·r² + π·r·l`, `V = π·r²·h / 3`, `α = 360°·r / l`],
  view: (m) => ({ solid: Math.max(2 * m.r, m.h), net: 2 * m.r + Math.hypot(m.r, m.h) }),
  measures(p) { const l = Math.hypot(p.r, p.h), S = Math.PI * p.r * p.r + Math.PI * p.r * l, V = Math.PI * p.r * p.r * p.h / 3;
    return { area: S, volume: V, show: [[`קו יוצר l`, l, UNIT], [`זווית הגזרה α`, 360 * p.r / l, '°'], [`שטח פנים S`, S, UNIT + '²'], [`נפח V`, V, UNIT + '³']] }; },
  height: (p) => p.h,
  section: (p, z) => Math.PI * (p.r * (1 - z / p.h)) ** 2,
  faces(p) { const l = Math.hypot(p.r, p.h), F = [], base = [];
    for (let i = 0; i < N; i++) { const x = p.r * Math.cos(ring(i)), y = p.r * Math.sin(ring(i)); base.push({ a: [x, y, 0], n: [x, y] }); }
    F.push({ color: '#ffc250', pts: base.slice().reverse(), edge: false });
    const apex = { a: [0, 0, p.h], n: [0, p.r + l] };
    const arc = (i) => { const b = -Math.PI / 2 + (ring(i) - Math.PI / 2) * p.r / l;
      return { a: [p.r * Math.cos(ring(i)), p.r * Math.sin(ring(i)), 0], n: [l * Math.cos(b), p.r + l + l * Math.sin(b)] }; };
    for (let i = 0; i < N; i++) F.push({ color: '#5aa0ff', pts: [apex, arc(i), arc(i + 1)], edge: false });
    return F; },
  guides: (p) => [{ from: [0, 0, 0], to: [0, 0, p.h], label: 'h' }, { from: [0, 0, 0], to: [p.r, 0, 0], label: 'r' }],
  fig: (f) => coneFig(f),
};
// ציור קטן של חרוט לשאלה בתרגול
function coneFig(f) {
  const r = +f.r || 3, h = isFinite(+f.h) ? +f.h : (isFinite(+f.l) ? Math.sqrt(Math.max(f.l * f.l - r * r, 1)) : 4);
  const k = 84 / Math.max(2 * r, h), rx = r * k, H = h * k, cx = 60, by = 100, ty = by - H, ry = Math.max(5, rx * 0.25);
  const t = (x, y, s, c, a) => `<text x="${x}" y="${y}" fill="${c}" font-size="12" font-weight="700" text-anchor="${a || 'middle'}" direction="ltr" unicode-bidi="embed">${s}</text>`;
  let s = `<svg viewBox="0 0 140 130" class="fig" role="img" aria-label="חרוט">` +
    `<path d="M${cx - rx} ${by} L${cx} ${ty} L${cx + rx} ${by}" fill="#dbe7ff" stroke="#2563eb" stroke-width="2"/>` +
    `<ellipse cx="${cx}" cy="${by}" rx="${rx}" ry="${ry}" fill="#c7d8fb" stroke="#2563eb" stroke-width="2"/>` +
    `<line x1="${cx}" y1="${by}" x2="${cx + rx}" y2="${by}" stroke="#d63f3f" stroke-width="2"/>`;
  if (f.h !== undefined) s += `<line x1="${cx}" y1="${by}" x2="${cx}" y2="${ty}" stroke="#0d9488" stroke-width="2" stroke-dasharray="4 3"/>` + t(cx - 6, (by + ty) / 2 + 4, 'h = ' + f.h, '#0d9488', 'end');
  s += t(cx + rx / 2, by + ry + 15, 'r = ' + f.r, '#d63f3f');
  if (f.l !== undefined) s += t(cx + rx / 2 + 6, (by + ty) / 2 - 4, 'l = ' + f.l, '#b45309', 'start');
  return s + '</svg>';
}

// ===== 3. השלד: לא משנים מכאן =====
const SLIDERS = G.sliders.map(s => ({ ...s, unit: UNIT }));
const VIEW = (() => { const m = Object.fromEntries(SLIDERS.map(s => [s.id, s.max])), v = G.view(m); return { solid: 1.2 * v.solid, net: 1.2 * v.net }; })();
const measures = (p) => G.measures(p), height = (p) => G.height(p), section = (p, z) => G.section(p, z), faces = (p) => G.faces(p), guides = (p) => G.guides(p);
function afterText(p0, p) {
  const ch = SLIDERS.filter(s => p0[s.id] !== p[s.id]).map(s => `${s.label}: מ-${nu(p0[s.id], UNIT)} ל-${nu(p[s.id], UNIT)}`).join('. ');
  const m0 = measures(p0), m1 = measures(p);
  return `${ch}. הנפח עבר מ-${nu(m0.volume, UNIT + '³')} ל-${nu(m1.volume, UNIT + '³')}, פי ${nu(m1.volume / m0.volume)}. ` +
         `שטח הפנים עבר מ-${nu(m0.area, UNIT + '²')} ל-${nu(m1.area, UNIT + '²')}, פי ${nu(m1.area / m0.area)}.`;
}
let P = {}, P0 = null, guess = null, yaw = 0.6, pitch = 1.05, T = 0, offScreen = false;
const el = (id) => document.getElementById(id);
const fmt = (x) => (typeof x !== 'number' || !isFinite(x)) ? '—' : Number.isInteger(x) ? String(x) : (Math.abs(x) >= 100 ? x.toFixed(0) : Math.abs(x) >= 10 ? x.toFixed(1) : x.toFixed(2));
const nu = (x, u) => '⁦' + fmt(x) + (u ? (u === '°' ? '' : ' ') + u : '') + '⁩';
const numUnit = (x, u) => { const b = document.createElement('bdi'); b.dir = 'ltr'; b.textContent = fmt(x) + (u ? (u === '°' ? '' : ' ') + u : ''); return b; };
const lerp = (a, b, t) => a + (b - a) * t;
function pos(pt, t) { const n = pt.n || pt.a; return [lerp(pt.a[0], n[0], t), lerp(pt.a[1], n[1], t), lerp(pt.a[2], 0, t)]; }
const camT = () => Math.min(1, T / 0.4), netT = () => Math.max(0, (T - 0.4) / 0.6);
const wrap = (a) => Math.atan2(Math.sin(a), Math.cos(a));
function view(v) { const yy = lerp(wrap(yaw), 0, camT()), c = Math.cos(yy), s = Math.sin(yy); const x = v[0] * c - v[1] * s, y = v[0] * s + v[1] * c;
  const pp = lerp(pitch, 0, camT()); return { x, up: y * Math.cos(pp) + v[2] * Math.sin(pp), depth: v[2] * Math.cos(pp) - y * Math.sin(pp) }; }
function polyArea2D(q) { let s = 0; for (let i = 0; i < q.length; i++) { const a = q[i], b = q[(i + 1) % q.length]; s += a[0] * b[1] - b[0] * a[1]; } return Math.abs(s) / 2; }
function polyArea3D(q) { let x = 0, y = 0, z = 0; for (let i = 1; i < q.length - 1; i++) { const u = q[i].map((v, k) => v - q[0][k]), w = q[i + 1].map((v, k) => v - q[0][k]);
  x += u[1] * w[2] - u[2] * w[1]; y += u[2] * w[0] - u[0] * w[2]; z += u[0] * w[1] - u[1] * w[0]; } return Math.hypot(x, y, z) / 2; }
function checks(p) {
  const F = faces(p), m = measures(p), H = height(p), n = 200; let v = 0;
  for (let i = 0; i <= n; i++) { const w = (i === 0 || i === n) ? 1 : (i % 2 ? 4 : 2); v += w * section(p, H * i / n); }
  v *= H / n / 3;
  const net = F.reduce((s, f) => s + polyArea2D(f.pts.map(q => q.n)), 0);
  return { m, solid: F.reduce((s, f) => s + polyArea3D(f.pts.map(q => q.a)), 0), net, slices: v };
}
const near = (a, b) => Math.abs(a - b) <= 0.01 * Math.abs(a) + 1e-9;
// המידות נפתחות אחרי ניחוש, או כשמגיעים לשאלת החקר
const INPUTS = [];
function unlock() { INPUTS.forEach(r => r.disabled = false); el('lock').hidden = true; }
function buildApplet() {
  mixed(el('q'), TEXT.question);
  G.formulas.forEach((f) => { const d = document.createElement('div'); d.className = 'formula'; d.textContent = f; el('formulas').appendChild(d); });
  SLIDERS.forEach((sl) => { P[sl.id] = sl.value; });
  const inputs = INPUTS;
  el('lock').onclick = () => el('predict').scrollIntoView({ behavior: 'smooth' });
  TEXT.options.forEach((o, i) => { const b = document.createElement('button'); b.className = 'opt'; mixed(b, o);
    b.onclick = () => { guess = i; P0 = { ...P }; document.querySelectorAll('#opts .opt').forEach(x => x.classList.remove('chosen')); b.classList.add('chosen');
      unlock(); el('after').hidden = true; };
    el('opts').appendChild(b); });
  SLIDERS.forEach((sl) => { const l = document.createElement('label'); const r = document.createElement('input');
    Object.assign(r, { type: 'range', min: sl.min, max: sl.max, step: sl.step, value: sl.value, disabled: true }); r.dir = 'ltr'; inputs.push(r);
    const show = () => { P[sl.id] = +r.value; l.replaceChildren(sl.label + ': ', numUnit(P[sl.id], sl.unit), r); render(); };
    r.oninput = () => { show(); showAfter(); }; el('sliders').appendChild(l); show(); });
  const u = el('unfold');
  u.oninput = () => { T = +u.value / 100; el('unfoldVal').textContent = u.value + '%'; render(); };
  let drag = null; const cv = el('cv');
  cv.onpointerdown = (e) => { drag = [e.clientX, e.clientY]; cv.setPointerCapture(e.pointerId); };
  cv.onpointermove = (e) => { if (!drag) return; yaw -= (e.clientX - drag[0]) * 0.01; pitch = Math.min(1.5, Math.max(0, pitch + (e.clientY - drag[1]) * 0.01)); drag = [e.clientX, e.clientY]; render(); };
  cv.onpointerup = () => { drag = null; };
  addEventListener('resize', render);
}
function showAfter() { if (guess === null || !P0 || SLIDERS.every(s => P[s.id] === P0[s.id])) return;
  el('afterText').textContent = `ניחשתם: ${TEXT.options[guess]}. ` + afterText(P0, P); el('after').hidden = false; }
function render() {
  if (!APPLET || el('s2').hidden) return;
  const cv = el('cv'), r = devicePixelRatio || 1, W = cv.clientWidth, Hh = cv.clientHeight;
  cv.width = W * r; cv.height = Hh * r; const ctx = cv.getContext('2d'); ctx.setTransform(r, 0, 0, r, 0, 0); ctx.clearRect(0, 0, W, Hh);
  const k = Math.min(W, Hh) / lerp(VIEW.solid, VIEW.net, netT()), cx = W / 2, cy = Hh / 2;
  const F = faces(P), zc = lerp(height(P) / 2, 0, netT());
  const NP = F.flatMap(f => f.pts.map(q => q.n)), mid = (i) => (Math.min(...NP.map(q => q[i])) + Math.max(...NP.map(q => q[i]))) / 2;
  const nx0 = lerp(0, mid(0), netT()), ny0 = lerp(0, mid(1), netT());
  const scr = (v) => { const w = view([v[0] - nx0, v[1] - ny0, v[2] - zc]); return [cx + w.x * k, cy - w.up * k, w.depth]; };
  offScreen = false;
  const polys = F.map(f => { const q = f.pts.map(pt => scr(pos(pt, netT()))); return { f, q, d: q.reduce((s, v) => s + v[2], 0) / q.length }; });
  polys.sort((a, b) => a.d - b.d);
  for (const { f, q } of polys) {
    ctx.beginPath(); q.forEach(([x, y], i) => { if (x < 0 || y < 0 || x > W || y > Hh) offScreen = true; i ? ctx.lineTo(x, y) : ctx.moveTo(x, y); }); ctx.closePath();
    const u = q[1].map((v, i) => v - q[0][i]), w = q[q.length - 1].map((v, i) => v - q[0][i]);
    const nx = u[1] * w[2] - u[2] * w[1], nyy = u[2] * w[0] - u[0] * w[2], nz = u[0] * w[1] - u[1] * w[0];
    const lit = Math.abs(nz) / (Math.hypot(nx, nyy, nz) || 1);
    ctx.fillStyle = f.color; ctx.fill();
    ctx.fillStyle = `rgba(0,0,0,${(0.45 * (1 - lit)).toFixed(3)})`; ctx.fill();
    if (f.edge) { ctx.strokeStyle = '#0f1b2d'; ctx.lineWidth = 1.5; ctx.stroke(); }
    else { ctx.strokeStyle = f.color; ctx.lineWidth = 0.8; ctx.globalAlpha = 0.6; ctx.stroke(); ctx.globalAlpha = 1; }
  }
  if (T === 0) for (const g of guides(P)) { const a = scr(g.from), b = scr(g.to);
    ctx.setLineDash([5, 4]); ctx.strokeStyle = '#fff'; ctx.lineWidth = 2; ctx.beginPath(); ctx.moveTo(a[0], a[1]); ctx.lineTo(b[0], b[1]); ctx.stroke(); ctx.setLineDash([]);
    ctx.fillStyle = '#fff'; ctx.font = 'bold 18px system-ui'; ctx.fillText(g.label, (a[0] + b[0]) / 2 + 6, (a[1] + b[1]) / 2 - 6); }
  const box = el('vals'); box.innerHTML = '';
  SLIDERS.map(s => [s.label, P[s.id], s.unit]).concat(measures(P).show).forEach(([n, v, u]) => { const d = document.createElement('div'); d.className = 'val'; d.append(n + ': ', numUnit(v, u)); box.appendChild(d); });
}
// טקסט עברי עם נוסחה: כל קטע של נוסחה או מספר נשאר משמאל לימין
const LTR = /(?:[A-Za-z0-9α-ω√π]|\((?=[A-Za-z0-9α-ω√π]))(?:[A-Za-z0-9α-ω√π²³·=+\-*/()≈°ₐ' ]|\.(?=[0-9])|,(?= [A-Za-zα-ω]ₐ? ?=))*[A-Za-z0-9α-ω²³)°πₐ]|[A-Za-z0-9α-ωπ]/g;
// סוגר שבן הזוג שלו בטקסט העברי, כמו "(מכפלת ... 12π)", לא נכנס לנוסחה: חותכים את הנוסחה סביבו
function runs(s) { const out = [];
  for (const m of s.matchAll(LTR)) { const a = m.index, z = a + m[0].length, st = [], cut = [];
    for (let k = a; k < z; k++) if (s[k] === '(') st.push(k); else if (s[k] === ')') { if (st.length) st.pop(); else cut.push(k); }
    let b = a; for (const c of [...cut, ...st].sort((x, y) => x - y).concat(z)) { const p = s.slice(b, c);
      if (/[A-Za-z0-9α-ω√π]/.test(p)) out.push([b + p.length - p.trimStart().length, b + p.trimEnd().length]); b = c + 1; } }
  return out; }
function mixed(node, s) { node.replaceChildren(); let i = 0;
  for (const [a, z] of runs(s)) {
    // ו-, ב-, ל-, כש-, מ- וסוגר פותח לפני הנוסחה, וסוגר, פסיק או נקודה אחריה, נשארים איתה באותה שורה
    const p = s.slice(i, a).match(/(?:(?:^|\s)([א-ת]{1,3}-))?(\(*)$/), pre = (p[1] || '') + p[2], post = s.slice(z).match(/^\)*[%.,:;!?]*/)[0];
    node.append(s.slice(i, a - pre.length)); const b = document.createElement('bdi'); b.dir = 'ltr'; b.textContent = s.slice(a, z);
    const w = document.createElement('span'); w.className = 'nw'; w.append(pre, b, post); node.append(w); i = z + post.length; }
  node.append(s.slice(i)); return node; }
// מספר מהתלמיד: 37.7, 37,7 או 12π
function readNum(s) { s = String(s).trim().replace(/,/g, '.').replace(/\s+/g, '').replace(/pi/i, 'π');
  const m = s.match(/^(-?\d*\.?\d*)\*?π$/); if (m) return (m[1] === '' || m[1] === '-' ? (m[1] === '-' ? -1 : 1) : +m[1]) * Math.PI;
  return s === '' ? NaN : +s; }
const right = (x, ans) => isFinite(x) && Math.abs(x - ans) <= Math.max(0.01 * Math.abs(ans), 0.01);
const done = new Set();
function buildPractice() {
  mixed(el('howto'), TEXT.howto);
  QUESTIONS.forEach((Q, i) => {
    const box = document.createElement('div'); box.className = 'qa'; const body = document.createElement('div'); body.className = 'body';
    const q = document.createElement('div'); q.className = 'qt'; mixed(q, `${i + 1}. ${Q.q}`);
    if (Q.level) { const t = document.createElement('span'); t.className = 'tag'; t.textContent = Q.level; q.appendChild(t); }
    const row = document.createElement('div'); row.className = 'row';
    const inp = document.createElement('input'); inp.inputMode = 'decimal'; inp.dir = 'ltr'; inp.setAttribute('aria-label', `תשובה לשאלה ${i + 1}`);
    const unit = document.createElement('bdi'); unit.dir = 'ltr'; unit.textContent = Q.unit || '';
    const btn = document.createElement('button'); btn.className = 'main'; btn.textContent = 'לבדוק';
    const fb = document.createElement('div'), tip = document.createElement('div'), solBtn = document.createElement('button'), sol = document.createElement('div');
    tip.className = 'tip'; tip.hidden = true; mixed(tip, 'רמז: ' + Q.tip);
    solBtn.textContent = 'להראות פתרון'; solBtn.hidden = true; solBtn.style.marginTop = '6px'; sol.className = 'tip'; sol.hidden = true; mixed(sol, 'פתרון: ' + Q.sol);
    let tries = 0;
    const mark = (ok) => { if (ok) { fb.className = 'ok'; fb.textContent = '✓ נכון!'; done.add(i); tip.hidden = true; box.classList.add('done'); }
      else { tries++; fb.className = 'bad'; fb.textContent = '✗ עוד לא. כדאי לנסות שוב.'; tip.hidden = false; if (tries >= 2) solBtn.hidden = false; }
      score(); };
    const check = () => { const x = readNum(inp.value);
      if (!isFinite(x)) { fb.className = 'bad'; fb.textContent = 'צריך לכתוב מספר.'; return; }
      mark(right(x, Q.ans)); };
    solBtn.onclick = () => { sol.hidden = false; };
    if (Q.choices) Q.choices.forEach((c, k) => { const b = document.createElement('button'); b.className = 'opt'; mixed(b, c);
      b.onclick = () => { box.querySelectorAll('.opt').forEach(x => x.classList.remove('chosen')); b.classList.add('chosen'); mark(k === Q.ans); }; row.appendChild(b); });
    else { btn.onclick = check; inp.onkeydown = (e) => { if (e.key === 'Enter') check(); }; row.append(inp, unit, btn); }
    body.append(q, row, fb, tip, solBtn, sol); box.append(body);
    if (APPLET && Q.fig) box.insertAdjacentHTML('beforeend', G.fig(Q.fig));
    el('practice').appendChild(box);
  });
  score();
}
function score() { el('score').textContent = `פתרתם ${done.size} מתוך ${QUESTIONS.length}.`; el('barFill').style.width = (100 * done.size / QUESTIONS.length) + '%';
  if (done.size === QUESTIONS.length) { el('score').textContent += ' כל הכבוד! עכשיו לשאלת החקר עם בן או בת הזוג.'; } }
function teacherTable() {
  const out = [];
  const t1 = document.createElement('table');
  [['שאלה', 'התשובה הנכונה'], ...QUESTIONS.map((Q, i) => [String(i + 1), Q.choices ? String(Q.choices[Q.ans]) : fmt(Q.ans) + (Q.unit ? (Q.unit === '°' ? '' : ' ') + Q.unit : '')])]
    .forEach((r, i) => { const tr = t1.insertRow(); r.forEach(v => { const c = document.createElement(i ? 'td' : 'th'); c.textContent = v; tr.appendChild(c); }); });
  const bad = QUESTIONS.filter(Q => Q.choices ? !(Q.ans >= 0 && Q.ans < Q.choices.length && Number.isInteger(Q.ans)) : !isFinite(Q.ans)).length;
  const m0 = document.createElement('p'); m0.className = bad ? 'bad' : 'ok';
  m0.textContent = bad ? `✗ ב-${bad} שאלות אין תשובה נכונה תקינה. לא להשתמש לפני תיקון.` : `✓ לכל ${QUESTIONS.length} השאלות יש תשובה נכונה. לפתור 1 ביד ולהשוות לטבלה.`;
  out.push(t1, m0);
  if (APPLET) {
    const sets = [Object.fromEntries(SLIDERS.map(s => [s.id, s.min])), Object.fromEntries(SLIDERS.map(s => [s.id, s.value])), Object.fromEntries(SLIDERS.map(s => [s.id, s.max]))];
    const tb = document.createElement('table'); tb.className = 'wide'; let allOk = true;
    [[...SLIDERS.map(s => s.id), `S נוסחה`, `S מהפאות`, `S מהפריסה`, `V נוסחה`, `V מפרוסות`], ...sets.map(p => { const c = checks(p); const ok = near(c.m.area, c.solid) && near(c.m.area, c.net) && near(c.m.volume, c.slices); allOk = allOk && ok;
      return [...SLIDERS.map(s => fmt(p[s.id])), fmt(c.m.area), fmt(c.solid), fmt(c.net), fmt(c.m.volume), fmt(c.slices)]; })]
      .forEach((r, i, all) => { const tr = tb.insertRow(); r.forEach((v, j) => { const c = document.createElement(i ? 'td' : 'th'); c.textContent = v; if (i) c.dataset.h = all[0][j]; tr.appendChild(c); }); });
    const msg = document.createElement('p'); msg.className = allOk ? 'ok' : 'bad';
    msg.textContent = allOk ? `✓ הנוסחאות של ${G.name} מתאימות לציור (הפרש קטן מ-1%).` : `✗ יש הפרש של יותר מ-1% בין הנוסחה לציור. לא להשתמש לפני תיקון.`;
    out.push(tb, msg);
  }
  const notes = document.createElement('div');
  notes.append(mixed(document.createElement('p'), 'התשובה לשאלת החקר: ' + TEXT.researchAnswer));
  const ol = document.createElement('ol'); TEXT.exit.forEach((x) => ol.appendChild(mixed(document.createElement('li'), x.a)));
  notes.append(document.createTextNode('התשובות לכרטיס היציאה:'), ol); out.push(notes);
  el('teacher').replaceChildren(...out);
}
// השלבים והמעבר ביניהם
const STAGES = [['s1', 'הקניה', 15], ['s2', 'יישומון', 0], ['s3', 'תרגול', 15], ['s4', 'חקר בזוגות', 10], ['s5', 'כרטיס יציאה', 5]].filter(s => APPLET || s[0] !== 's2');
function go(id) { if (APPLET && id === 's4') unlock(); STAGES.forEach(([s]) => { el(s).hidden = s !== id; el('t_' + s).classList.toggle('on', s === id); }); scrollTo(0, 0); render(); }
// פתיחה: מה יש בכל שלב
const ABOUT = { s1: `לומדים את הנוסחאות ורואים דוגמה פתורה`, s2: `מנחשים, ואז משנים את הגוף ורואים מה קורה`, s3: `פותרים שאלות, והדף בודק מיד`, s4: `עובדים בזוג, על מכשיר אחד`, s5: `עונים לבד על 3 שאלות קצרות` };
STAGES.forEach(([s, name, min]) => { const li = document.createElement('li'); li.append(Object.assign(document.createElement('b'), { textContent: name }), (min ? ` (${min} דקות)` : '') + ': ' + ABOUT[s]); el('introSteps').appendChild(li); });
if (APPLET) { el('pairStep').textContent = `עובדים בזוג על מכשיר אחד: משנים את המידות ביישומון, משווים ובודקים יחד.`; el('toApplet').hidden = false; }
el('toApplet').onclick = () => { el('backRes').hidden = false; go('s2'); };
el('backRes').onclick = () => go('s4');
STAGES.forEach(([s, name, min], k) => { const b = document.createElement('button'); b.id = 't_' + s; b.innerHTML = `<b>${k + 1}</b>${name}` + (min ? ` <small>· ${min} דק'</small>` : ''); b.onclick = () => go(s); el('nav').appendChild(b);
  const sec = el(s), n = sec.querySelector('.n'); if (n) n.textContent = k + 1;
  if (k < STAGES.length - 1) { const nb = document.createElement('button'); nb.className = 'next'; nb.textContent = `לשלב הבא: ${STAGES[k + 1][1]} ←`; nb.onclick = () => go(STAGES[k + 1][0]); sec.appendChild(nb); } });
el('title').textContent = TEXT.title; el('grade').textContent = TEXT.grade || ''; mixed(el('goal'), TEXT.goal); mixed(el('research'), TEXT.research);
mixed(el('opening'), TEXT.opening); mixed(el('exTitle'), TEXT.example.title); mixed(el('mistake'), TEXT.mistake);
TEXT.teach.forEach((t) => el('teach').appendChild(mixed(document.createElement('p'), t)));
TEXT.example.steps.forEach((t, k) => { const li = mixed(document.createElement('li'), t); li.hidden = k > 0; el('exSteps').appendChild(li); });
const showStep = (all) => { const hid = [...el('exSteps').children].filter(li => li.hidden); (all ? hid : hid.slice(0, 1)).forEach(li => li.hidden = false);
  if (hid.length <= 1 || all) { el('stepBtn').hidden = true; el('allBtn').hidden = true; } };
el('stepBtn').onclick = () => showStep(false); el('allBtn').onclick = () => showStep(true); if (TEXT.example.steps.length < 2) showStep(true);
TEXT.exit.forEach((x, k) => { const li = mixed(document.createElement('li'), x.q); const ta = document.createElement('textarea'); ta.setAttribute('aria-label', `תשובה לשאלה ${k + 1}`); li.appendChild(ta); el('exit').appendChild(li); });
el('teacherBtn').onclick = () => { el('teacher').hidden = !el('teacher').hidden; teacherTable(); };
if (APPLET) buildApplet();
buildPractice();
go('s1');
</script>
</body>
</html>
```

## גופים אחרים: הבלוק שמחליף את בלוק 2

בגוף שאינו חרוט: מוחקים מהשלד את כל השורות מ-`// ===== 2.` ועד לפני `// ===== 3.`, ומדביקים במקומן את הבלוק של הגוף, אות באות. בדף יש תמיד בלוק 2 אחד בלבד.

### קובייה

```js
// ===== 2. הגוף: קובייה. מחליפים בבלוק הזה את כל בלוק 2 של החרוט, ולא משנים בו דבר =====
const G = {
  name: `הקובייה`,
  sliders: [{ id: 'a', label: `צלע a`, min: 1, max: 6, step: 0.5, value: 3 }],
  formulas: [`S = 6·a²`, `V = a³`, `d = a·√3`],
  view: (m) => ({ solid: m.a * Math.sqrt(3), net: 4 * m.a }),
  measures(p) { const S = 6 * p.a * p.a, V = p.a ** 3;
    return { area: S, volume: V, show: [[`שטח פאה אחת`, p.a * p.a, UNIT + '²'], [`אלכסון הקובייה d`, p.a * Math.sqrt(3), UNIT], [`שטח פנים S`, S, UNIT + '²'], [`נפח V`, V, UNIT + '³']] }; },
  height: (p) => p.a,
  section: (p) => p.a * p.a,
  faces: (p) => boxFaces(p.a, p.a, p.a),
  guides: (p) => [{ from: [-p.a / 2, -p.a / 2, 0], to: [p.a / 2, -p.a / 2, 0], label: 'a' }],
  fig: (f) => { const a = isFinite(+f.a) ? +f.a : 3; return boxFig(f, a, a, a); },
};
// תיבה: 6 פאות. בפריסה כל פאה נפתחת סביב הצלע שלה, והמכסה נפתח עם הפאה האחורית
function boxFaces(a, b, c) { const x = a / 2, y = b / 2, F = [];
  const face = (color, Q, m) => F.push({ color, edge: true, pts: Q.map(([X, Y, Z]) => ({ a: [X, Y, Z], n: m(X, Y, Z) })) });
  face('#ffc250', [[-x, -y, 0], [x, -y, 0], [x, y, 0], [-x, y, 0]], (X, Y) => [X, Y]);
  face('#5aa0ff', [[-x, -y, 0], [x, -y, 0], [x, -y, c], [-x, -y, c]], (X, Y, Z) => [X, -y - Z]);
  face('#5aa0ff', [[-x, y, 0], [x, y, 0], [x, y, c], [-x, y, c]], (X, Y, Z) => [X, y + Z]);
  face('#4f8ff0', [[x, -y, 0], [x, y, 0], [x, y, c], [x, -y, c]], (X, Y, Z) => [x + Z, Y]);
  face('#4f8ff0', [[-x, -y, 0], [-x, y, 0], [-x, y, c], [-x, -y, c]], (X, Y, Z) => [-x - Z, Y]);
  face('#7fd6c2', [[-x, -y, c], [x, -y, c], [x, y, c], [-x, y, c]], (X, Y) => [X, 2 * y + c - Y]);
  return F; }
// ציור קטן של תיבה לשאלה בתרגול. המפתחות: a, b, c, ו-d לאלכסון
function boxFig(f, A, B, C) { const x = A / 2, y = B / 2, p = (i, j, z) => [i * x, j * y, z], L = [], M = [], back = (i, j) => i === -1 && j === 1;
  [[-1, -1], [1, -1], [1, 1], [-1, 1]].forEach(([i, j], n, all) => { const [i2, j2] = all[(n + 1) % 4];
    L.push([p(i, j, 0), p(i2, j2, 0), back(i, j) || back(i2, j2)], [p(i, j, C), p(i2, j2, C)], [p(i, j, 0), p(i, j, C), back(i, j)]); });
  if (f.a !== undefined) M.push([p(0, -1, 0), 'a = ' + f.a, '#d63f3f', 0, 15]);
  if (f.b !== undefined) M.push([p(1, 0, 0), 'b = ' + f.b, '#b45309', 24, 10]);
  if (f.c !== undefined) M.push([p(-1, -1, C / 2), 'c = ' + f.c, '#0d9488', -20, 4]);
  if (f.d !== undefined) { L.push([p(-1, -1, 0), p(1, 1, C), true, '#7c3aed']); M.push([p(0, 0, C / 2), 'd = ' + f.d, '#7c3aed', 0, -8]); }
  return sketch(L, M); }
// ציור קטן: קווים [מנקודה, לנקודה, מקווקו, צבע] ותוויות [נקודה, טקסט, צבע, הזזה ימינה, הזזה למטה]
function sketch(L, M) { const pr = (p) => [p[0] + 0.45 * p[1], -p[2] - 0.3 * p[1]], Q = L.flatMap(l => [pr(l[0]), pr(l[1])]);
  const lo = [0, 1].map(i => Math.min(...Q.map(q => q[i]))), hi = [0, 1].map(i => Math.max(...Q.map(q => q[i])));
  const k = Math.min(84 / (hi[0] - lo[0] || 1), 76 / (hi[1] - lo[1] || 1)), S = (p) => { const q = pr(p); return [70 + (q[0] - (lo[0] + hi[0]) / 2) * k, 62 + (q[1] - (lo[1] + hi[1]) / 2) * k]; };
  let s = `<svg viewBox="0 0 140 130" class="fig" role="img" aria-label="${G.name}">`;
  for (const [a, b, d, c] of L) { const [x1, y1] = S(a), [x2, y2] = S(b); s += `<line x1="${x1.toFixed(1)}" y1="${y1.toFixed(1)}" x2="${x2.toFixed(1)}" y2="${y2.toFixed(1)}" stroke="${c || '#2563eb'}" stroke-width="2"${d ? ' stroke-dasharray="4 3"' : ''}/>`; }
  for (const [p, t, c, dx, dy] of M) { const [x, y] = S(p), w = 3.6 * t.length, X = Math.min(136 - w, Math.max(4 + w, x + dx)), Y = Math.min(126, Math.max(12, y + dy)); s += `<text x="${X.toFixed(1)}" y="${Y.toFixed(1)}" stroke="#fff" stroke-width="3" paint-order="stroke" fill="${c}" font-size="12" font-weight="700" text-anchor="middle" direction="ltr" unicode-bidi="embed">${t}</text>`; }
  return s + '</svg>'; }
```

### תיבה

```js
// ===== 2. הגוף: תיבה. מחליפים בבלוק הזה את כל בלוק 2 של החרוט, ולא משנים בו דבר =====
const G = {
  name: `התיבה`,
  sliders: [{ id: 'a', label: `אורך a`, min: 1, max: 6, step: 0.5, value: 4 }, { id: 'b', label: `רוחב b`, min: 1, max: 6, step: 0.5, value: 3 }, { id: 'c', label: `גובה c`, min: 1, max: 6, step: 0.5, value: 2 }],
  formulas: [`S = 2·(a·b + a·c + b·c)`, `V = a·b·c`, `d = √(a² + b² + c²)`],
  view: (m) => ({ solid: Math.hypot(m.a, m.b, m.c), net: Math.max(m.a + 2 * m.c, 2 * m.b + 2 * m.c) }),
  measures(p) { const S = 2 * (p.a * p.b + p.a * p.c + p.b * p.c), V = p.a * p.b * p.c;
    return { area: S, volume: V, show: [[`שטח הבסיס a·b`, p.a * p.b, UNIT + '²'], [`אלכסון התיבה d`, Math.hypot(p.a, p.b, p.c), UNIT], [`שטח פנים S`, S, UNIT + '²'], [`נפח V`, V, UNIT + '³']] }; },
  height: (p) => p.c,
  section: (p) => p.a * p.b,
  faces: (p) => boxFaces(p.a, p.b, p.c),
  guides: (p) => [{ from: [-p.a / 2, -p.b / 2, 0], to: [p.a / 2, -p.b / 2, 0], label: 'a' }, { from: [p.a / 2, -p.b / 2, p.c], to: [p.a / 2, p.b / 2, p.c], label: 'b' }, { from: [p.a / 2, -p.b / 2, 0], to: [p.a / 2, -p.b / 2, p.c], label: 'c' }],
  fig: (f) => { const v = (k, d) => isFinite(+f[k]) ? +f[k] : d; return boxFig(f, v('a', 4), v('b', 3), v('c', 2)); },
};
// תיבה: 6 פאות. בפריסה כל פאה נפתחת סביב הצלע שלה, והמכסה נפתח עם הפאה האחורית
function boxFaces(a, b, c) { const x = a / 2, y = b / 2, F = [];
  const face = (color, Q, m) => F.push({ color, edge: true, pts: Q.map(([X, Y, Z]) => ({ a: [X, Y, Z], n: m(X, Y, Z) })) });
  face('#ffc250', [[-x, -y, 0], [x, -y, 0], [x, y, 0], [-x, y, 0]], (X, Y) => [X, Y]);
  face('#5aa0ff', [[-x, -y, 0], [x, -y, 0], [x, -y, c], [-x, -y, c]], (X, Y, Z) => [X, -y - Z]);
  face('#5aa0ff', [[-x, y, 0], [x, y, 0], [x, y, c], [-x, y, c]], (X, Y, Z) => [X, y + Z]);
  face('#4f8ff0', [[x, -y, 0], [x, y, 0], [x, y, c], [x, -y, c]], (X, Y, Z) => [x + Z, Y]);
  face('#4f8ff0', [[-x, -y, 0], [-x, y, 0], [-x, y, c], [-x, -y, c]], (X, Y, Z) => [-x - Z, Y]);
  face('#7fd6c2', [[-x, -y, c], [x, -y, c], [x, y, c], [-x, y, c]], (X, Y) => [X, 2 * y + c - Y]);
  return F; }
// ציור קטן של תיבה לשאלה בתרגול. המפתחות: a, b, c, ו-d לאלכסון
function boxFig(f, A, B, C) { const x = A / 2, y = B / 2, p = (i, j, z) => [i * x, j * y, z], L = [], M = [], back = (i, j) => i === -1 && j === 1;
  [[-1, -1], [1, -1], [1, 1], [-1, 1]].forEach(([i, j], n, all) => { const [i2, j2] = all[(n + 1) % 4];
    L.push([p(i, j, 0), p(i2, j2, 0), back(i, j) || back(i2, j2)], [p(i, j, C), p(i2, j2, C)], [p(i, j, 0), p(i, j, C), back(i, j)]); });
  if (f.a !== undefined) M.push([p(0, -1, 0), 'a = ' + f.a, '#d63f3f', 0, 15]);
  if (f.b !== undefined) M.push([p(1, 0, 0), 'b = ' + f.b, '#b45309', 24, 10]);
  if (f.c !== undefined) M.push([p(-1, -1, C / 2), 'c = ' + f.c, '#0d9488', -20, 4]);
  if (f.d !== undefined) { L.push([p(-1, -1, 0), p(1, 1, C), true, '#7c3aed']); M.push([p(0, 0, C / 2), 'd = ' + f.d, '#7c3aed', 0, -8]); }
  return sketch(L, M); }
// ציור קטן: קווים [מנקודה, לנקודה, מקווקו, צבע] ותוויות [נקודה, טקסט, צבע, הזזה ימינה, הזזה למטה]
function sketch(L, M) { const pr = (p) => [p[0] + 0.45 * p[1], -p[2] - 0.3 * p[1]], Q = L.flatMap(l => [pr(l[0]), pr(l[1])]);
  const lo = [0, 1].map(i => Math.min(...Q.map(q => q[i]))), hi = [0, 1].map(i => Math.max(...Q.map(q => q[i])));
  const k = Math.min(84 / (hi[0] - lo[0] || 1), 76 / (hi[1] - lo[1] || 1)), S = (p) => { const q = pr(p); return [70 + (q[0] - (lo[0] + hi[0]) / 2) * k, 62 + (q[1] - (lo[1] + hi[1]) / 2) * k]; };
  let s = `<svg viewBox="0 0 140 130" class="fig" role="img" aria-label="${G.name}">`;
  for (const [a, b, d, c] of L) { const [x1, y1] = S(a), [x2, y2] = S(b); s += `<line x1="${x1.toFixed(1)}" y1="${y1.toFixed(1)}" x2="${x2.toFixed(1)}" y2="${y2.toFixed(1)}" stroke="${c || '#2563eb'}" stroke-width="2"${d ? ' stroke-dasharray="4 3"' : ''}/>`; }
  for (const [p, t, c, dx, dy] of M) { const [x, y] = S(p), w = 3.6 * t.length, X = Math.min(136 - w, Math.max(4 + w, x + dx)), Y = Math.min(126, Math.max(12, y + dy)); s += `<text x="${X.toFixed(1)}" y="${Y.toFixed(1)}" stroke="#fff" stroke-width="3" paint-order="stroke" fill="${c}" font-size="12" font-weight="700" text-anchor="middle" direction="ltr" unicode-bidi="embed">${t}</text>`; }
  return s + '</svg>'; }
```

### גליל

```js
// ===== 2. הגוף: גליל. מחליפים בבלוק הזה את כל בלוק 2 של החרוט, ולא משנים בו דבר =====
const TAU = 2 * Math.PI, N = 96;
const G = {
  name: `הגליל`,
  sliders: [{ id: 'r', label: `רדיוס הבסיס r`, min: 1, max: 4, step: 0.5, value: 2 }, { id: 'h', label: `גובה h`, min: 1, max: 8, step: 0.5, value: 4 }],
  formulas: [`M = 2·π·r·h`, `S = 2·π·r² + 2·π·r·h`, `V = π·r²·h`],
  view: (m) => ({ solid: Math.max(2 * m.r, m.h), net: Math.max(TAU * m.r, 4 * m.r + m.h) }),
  measures(p) { const M = TAU * p.r * p.h, S = TAU * p.r * p.r + M, V = Math.PI * p.r * p.r * p.h;
    return { area: S, volume: V, show: [[`שטח הבסיס π·r²`, Math.PI * p.r * p.r, UNIT + '²'], [`מעטפת M`, M, UNIT + '²'], [`שטח פנים S`, S, UNIT + '²'], [`נפח V`, V, UNIT + '³']] }; },
  height: (p) => p.h,
  section: (p) => Math.PI * p.r * p.r,
  // בפריסה: הבסיס נשאר, המעטפת נפתחת למלבן באורך 2·π·r, והמכסה נפתח מתחת למלבן
  faces(p) { const { r, h } = p, F = [], bot = [], top = [], t = (i) => Math.PI / 2 + TAU * i / N, P = (i, z) => [r * Math.cos(t(i)), r * Math.sin(t(i)), z], u = (i) => r * (t(i) - 1.5 * Math.PI);
    for (let i = 0; i < N; i++) { const [x, y] = P(i, 0); bot.push({ a: [x, y, 0], n: [x, y] }); top.push({ a: [x, y, h], n: [x, -2 * r - h - y] }); }
    F.push({ color: '#ffc250', pts: bot, edge: false }, { color: '#7fd6c2', pts: top, edge: false });
    for (let i = 0; i < N; i++) F.push({ color: '#5aa0ff', edge: false, pts: [{ a: P(i, 0), n: [u(i), -r] }, { a: P(i + 1, 0), n: [u(i + 1), -r] }, { a: P(i + 1, h), n: [u(i + 1), -r - h] }, { a: P(i, h), n: [u(i), -r - h] }] });
    return F; },
  guides: (p) => [{ from: [0, 0, 0], to: [0, 0, p.h], label: 'h' }, { from: [0, 0, 0], to: [p.r, 0, 0], label: 'r' }],
  // ציור קטן של גליל לשאלה בתרגול. המפתחות: r, h
  fig(f) { const v = (k, d) => isFinite(+f[k]) ? +f[k] : d, r = v('r', 2), h = v('h', 4), L = [], M = [], c = (a, z) => [r * Math.cos(a), r * Math.sin(a), z], a0 = Math.atan(0.45);
    for (let i = 0; i < 36; i++) { const a1 = TAU * i / 36, a2 = TAU * (i + 1) / 36, m = (a1 + a2) / 2, hid = Math.sin(m - a0) > 0;
      L.push([c(a1, 0), c(a2, 0), hid], [c(a1, h), c(a2, h)]); }
    L.push([c(a0, 0), c(a0, h)], [c(a0 + Math.PI, 0), c(a0 + Math.PI, h)], [[0, 0, 0], [r, 0, 0], false, '#d63f3f']);
    if (f.r !== undefined) M.push([[r / 2, 0, 0], 'r = ' + f.r, '#d63f3f', 0, 15]);
    if (f.h !== undefined) { L.push([[0, 0, 0], [0, 0, h], true, '#0d9488']); M.push([[0, 0, h / 2], 'h = ' + f.h, '#0d9488', -20, 4]); }
    return sketch(L, M); },
};
// ציור קטן: קווים [מנקודה, לנקודה, מקווקו, צבע] ותוויות [נקודה, טקסט, צבע, הזזה ימינה, הזזה למטה]
function sketch(L, M) { const pr = (p) => [p[0] + 0.45 * p[1], -p[2] - 0.3 * p[1]], Q = L.flatMap(l => [pr(l[0]), pr(l[1])]);
  const lo = [0, 1].map(i => Math.min(...Q.map(q => q[i]))), hi = [0, 1].map(i => Math.max(...Q.map(q => q[i])));
  const k = Math.min(84 / (hi[0] - lo[0] || 1), 76 / (hi[1] - lo[1] || 1)), S = (p) => { const q = pr(p); return [70 + (q[0] - (lo[0] + hi[0]) / 2) * k, 62 + (q[1] - (lo[1] + hi[1]) / 2) * k]; };
  let s = `<svg viewBox="0 0 140 130" class="fig" role="img" aria-label="${G.name}">`;
  for (const [a, b, d, c] of L) { const [x1, y1] = S(a), [x2, y2] = S(b); s += `<line x1="${x1.toFixed(1)}" y1="${y1.toFixed(1)}" x2="${x2.toFixed(1)}" y2="${y2.toFixed(1)}" stroke="${c || '#2563eb'}" stroke-width="2"${d ? ' stroke-dasharray="4 3"' : ''}/>`; }
  for (const [p, t, c, dx, dy] of M) { const [x, y] = S(p), w = 3.6 * t.length, X = Math.min(136 - w, Math.max(4 + w, x + dx)), Y = Math.min(126, Math.max(12, y + dy)); s += `<text x="${X.toFixed(1)}" y="${Y.toFixed(1)}" stroke="#fff" stroke-width="3" paint-order="stroke" fill="${c}" font-size="12" font-weight="700" text-anchor="middle" direction="ltr" unicode-bidi="embed">${t}</text>`; }
  return s + '</svg>'; }
```

### פירמידה ישרה עם בסיס ריבועי

```js
// ===== 2. הגוף: פירמידה ישרה עם בסיס ריבועי. מחליפים בבלוק הזה את כל בלוק 2 של החרוט, ולא משנים בו דבר =====
const G = {
  name: `הפירמידה`,
  sliders: [{ id: 'a', label: `צלע הבסיס a`, min: 1, max: 6, step: 0.5, value: 4 }, { id: 'h', label: `גובה h`, min: 1, max: 8, step: 0.5, value: 3 }],
  formulas: [`s = √(h² + (a/2)²)`, `S = a² + 2·a·s`, `V = a²·h / 3`],
  view: (m) => ({ solid: Math.max(m.a * Math.SQRT2, m.h), net: m.a + 2 * Math.hypot(m.h, m.a / 2) }),
  measures(p) { const s = Math.hypot(p.h, p.a / 2), S = p.a * p.a + 2 * p.a * s, V = p.a * p.a * p.h / 3;
    return { area: S, volume: V, show: [[`גובה הפאה הצדדית s`, s, UNIT], [`שטח הבסיס a²`, p.a * p.a, UNIT + '²'], [`שטח פנים S`, S, UNIT + '²'], [`נפח V`, V, UNIT + '³']] }; },
  height: (p) => p.h,
  section: (p, z) => (p.a * (1 - z / p.h)) ** 2,
  // בפריסה: הבסיס נשאר, וכל משולש נפתח החוצה סביב צלע הבסיס שלו
  faces(p) { const x = p.a / 2, s = Math.hypot(p.h, x), C = [[-x, -x], [x, -x], [x, x], [-x, x]], F = [{ color: '#ffc250', edge: true, pts: C.map(([X, Y]) => ({ a: [X, Y, 0], n: [X, Y] })) }];
    C.forEach(([X1, Y1], k) => { const [X2, Y2] = C[(k + 1) % 4], mx = (X1 + X2) / 2, my = (Y1 + Y2) / 2;
      F.push({ color: k % 2 ? '#4f8ff0' : '#5aa0ff', edge: true, pts: [{ a: [X1, Y1, 0], n: [X1, Y1] }, { a: [X2, Y2, 0], n: [X2, Y2] }, { a: [0, 0, p.h], n: [mx + mx / x * s, my + my / x * s] }] }); });
    return F; },
  guides: (p) => [{ from: [0, 0, 0], to: [0, 0, p.h], label: 'h' }, { from: [-p.a / 2, -p.a / 2, 0], to: [p.a / 2, -p.a / 2, 0], label: 'a' }, { from: [0, -p.a / 2, 0], to: [0, 0, p.h], label: 's' }],
  // ציור קטן של פירמידה לשאלה בתרגול. המפתחות: a, h, s
  fig(f) { const v = (k, d) => isFinite(+f[k]) ? +f[k] : d, a = v('a', 4), x = a / 2, H = isFinite(+f.h) ? +f.h : (isFinite(+f.s) ? Math.sqrt(Math.max(f.s * f.s - x * x, 1)) : 3);
    const C = [[-x, -x, 0], [x, -x, 0], [x, x, 0], [-x, x, 0]], T = [0, 0, H], L = [], M = [];
    C.forEach((q, k) => { L.push([q, C[(k + 1) % 4], k === 2 || k === 3], [q, T, k === 3]); });
    if (f.a !== undefined) M.push([[0, -x, 0], 'a = ' + f.a, '#d63f3f', 0, 15]);
    if (f.h !== undefined) { L.push([[0, 0, 0], T, true, '#0d9488']); M.push([[0, 0, H / 2], 'h = ' + f.h, '#0d9488', -20, 4]); }
    if (f.s !== undefined) { L.push([[0, -x, 0], T, false, '#7c3aed']); M.push([[0, -x / 2, H / 2], 's = ' + f.s, '#7c3aed', 22, 6]); }
    return sketch(L, M); },
};
// ציור קטן: קווים [מנקודה, לנקודה, מקווקו, צבע] ותוויות [נקודה, טקסט, צבע, הזזה ימינה, הזזה למטה]
function sketch(L, M) { const pr = (p) => [p[0] + 0.45 * p[1], -p[2] - 0.3 * p[1]], Q = L.flatMap(l => [pr(l[0]), pr(l[1])]);
  const lo = [0, 1].map(i => Math.min(...Q.map(q => q[i]))), hi = [0, 1].map(i => Math.max(...Q.map(q => q[i])));
  const k = Math.min(84 / (hi[0] - lo[0] || 1), 76 / (hi[1] - lo[1] || 1)), S = (p) => { const q = pr(p); return [70 + (q[0] - (lo[0] + hi[0]) / 2) * k, 62 + (q[1] - (lo[1] + hi[1]) / 2) * k]; };
  let s = `<svg viewBox="0 0 140 130" class="fig" role="img" aria-label="${G.name}">`;
  for (const [a, b, d, c] of L) { const [x1, y1] = S(a), [x2, y2] = S(b); s += `<line x1="${x1.toFixed(1)}" y1="${y1.toFixed(1)}" x2="${x2.toFixed(1)}" y2="${y2.toFixed(1)}" stroke="${c || '#2563eb'}" stroke-width="2"${d ? ' stroke-dasharray="4 3"' : ''}/>`; }
  for (const [p, t, c, dx, dy] of M) { const [x, y] = S(p), w = 3.6 * t.length, X = Math.min(136 - w, Math.max(4 + w, x + dx)), Y = Math.min(126, Math.max(12, y + dy)); s += `<text x="${X.toFixed(1)}" y="${Y.toFixed(1)}" stroke="#fff" stroke-width="3" paint-order="stroke" fill="${c}" font-size="12" font-weight="700" text-anchor="middle" direction="ltr" unicode-bidi="embed">${t}</text>`; }
  return s + '</svg>'; }
```

### מנסרה משולשת ישרה, הבסיס משולש שווה צלעות

```js
// ===== 2. הגוף: מנסרה משולשת ישרה, הבסיס משולש שווה צלעות. מחליפים בבלוק הזה את כל בלוק 2 של החרוט, ולא משנים בו דבר =====
const G = {
  name: `המנסרה`,
  sliders: [{ id: 'a', label: `צלע הבסיס a`, min: 1, max: 6, step: 0.5, value: 3 }, { id: 'h', label: `גובה h`, min: 1, max: 8, step: 0.5, value: 5 }],
  formulas: [`B = √3·a² / 4`, `S = 2·B + 3·a·h`, `V = B·h`],
  view: (m) => ({ solid: Math.max(m.a, m.h), net: Math.max(m.a + 2 * m.h, Math.sqrt(3) * m.a + m.h) }),
  measures(p) { const B = Math.sqrt(3) * p.a * p.a / 4, S = 2 * B + 3 * p.a * p.h, V = B * p.h;
    return { area: S, volume: V, show: [[`שטח הבסיס B`, B, UNIT + '²'], [`שטח פאה צדדית a·h`, p.a * p.h, UNIT + '²'], [`שטח פנים S`, S, UNIT + '²'], [`נפח V`, V, UNIT + '³']] }; },
  height: (p) => p.h,
  section: (p) => Math.sqrt(3) * p.a * p.a / 4,
  // בפריסה: הבסיס נשאר, כל מלבן נפתח החוצה סביב צלע הבסיס שלו, והמכסה נפתח עם המלבן הקדמי
  faces(p) { const R = p.a / Math.sqrt(3), q = R / 2, V3 = [90, 210, 330].map(d => [R * Math.cos(d * Math.PI / 180), R * Math.sin(d * Math.PI / 180)]);
    const F = [{ color: '#ffc250', edge: true, pts: V3.map(([X, Y]) => ({ a: [X, Y, 0], n: [X, Y] })) }, { color: '#7fd6c2', edge: true, pts: V3.map(([X, Y]) => ({ a: [X, Y, p.h], n: [X, -2 * q - p.h - Y] })) }];
    V3.forEach(([X1, Y1], k) => { const [X2, Y2] = V3[(k + 1) % 3], ux = (X1 + X2) / 2 / q, uy = (Y1 + Y2) / 2 / q;
      F.push({ color: ['#5aa0ff', '#4f8ff0', '#3f7fe0'][k], edge: true, pts: [[X1, Y1, 0], [X2, Y2, 0], [X2, Y2, p.h], [X1, Y1, p.h]].map(([X, Y, Z]) => ({ a: [X, Y, Z], n: [X + ux * Z, Y + uy * Z] })) }); });
    return F; },
  guides: (p) => { const R = p.a / Math.sqrt(3), A = [R * Math.cos(7 * Math.PI / 6), R * Math.sin(7 * Math.PI / 6)], B = [-A[0], A[1]];
    return [{ from: [...A, 0], to: [...B, 0], label: 'a' }, { from: [...B, 0], to: [...B, p.h], label: 'h' }]; },
  // ציור קטן של מנסרה לשאלה בתרגול. המפתחות: a, h
  fig(f) { const v = (k, d) => isFinite(+f[k]) ? +f[k] : d, a = v('a', 3), h = v('h', 5), R = a / Math.sqrt(3), L = [], M = [];
    const C = [90, 210, 330].map(d => [R * Math.cos(d * Math.PI / 180), R * Math.sin(d * Math.PI / 180)]);
    C.forEach(([X, Y], k) => { const [X2, Y2] = C[(k + 1) % 3]; L.push([[X, Y, 0], [X2, Y2, 0], k !== 1], [[X, Y, h], [X2, Y2, h]], [[X, Y, 0], [X, Y, h], k === 0]); });
    if (f.a !== undefined) M.push([[0, -R / 2, 0], 'a = ' + f.a, '#d63f3f', 0, 15]);
    if (f.h !== undefined) M.push([[C[2][0], C[2][1], h / 2], 'h = ' + f.h, '#0d9488', 22, 4]);
    return sketch(L, M); },
};
// ציור קטן: קווים [מנקודה, לנקודה, מקווקו, צבע] ותוויות [נקודה, טקסט, צבע, הזזה ימינה, הזזה למטה]
function sketch(L, M) { const pr = (p) => [p[0] + 0.45 * p[1], -p[2] - 0.3 * p[1]], Q = L.flatMap(l => [pr(l[0]), pr(l[1])]);
  const lo = [0, 1].map(i => Math.min(...Q.map(q => q[i]))), hi = [0, 1].map(i => Math.max(...Q.map(q => q[i])));
  const k = Math.min(84 / (hi[0] - lo[0] || 1), 76 / (hi[1] - lo[1] || 1)), S = (p) => { const q = pr(p); return [70 + (q[0] - (lo[0] + hi[0]) / 2) * k, 62 + (q[1] - (lo[1] + hi[1]) / 2) * k]; };
  let s = `<svg viewBox="0 0 140 130" class="fig" role="img" aria-label="${G.name}">`;
  for (const [a, b, d, c] of L) { const [x1, y1] = S(a), [x2, y2] = S(b); s += `<line x1="${x1.toFixed(1)}" y1="${y1.toFixed(1)}" x2="${x2.toFixed(1)}" y2="${y2.toFixed(1)}" stroke="${c || '#2563eb'}" stroke-width="2"${d ? ' stroke-dasharray="4 3"' : ''}/>`; }
  for (const [p, t, c, dx, dy] of M) { const [x, y] = S(p), w = 3.6 * t.length, X = Math.min(136 - w, Math.max(4 + w, x + dx)), Y = Math.min(126, Math.max(12, y + dy)); s += `<text x="${X.toFixed(1)}" y="${Y.toFixed(1)}" stroke="#fff" stroke-width="3" paint-order="stroke" fill="${c}" font-size="12" font-weight="700" text-anchor="middle" direction="ltr" unicode-bidi="embed">${t}</text>`; }
  return s + '</svg>'; }
```

## לפני ששולחים

בודקים 5 דברים: הקוד אחרי `← למלא` זהה לשלד; בגוף שאינו חרוט יש בדף בלוק 2 אחד בלבד, של הגוף; כל `ans` של מספר הוא חישוב ולא מספר מוכן; בצ'אט יש רק 3 השורות; ואין `$` בתשובה (חוץ מ-`${...}` בתוך הקוד). אם משהו חסר, מתקנים, ולא כותבים הסבר.
