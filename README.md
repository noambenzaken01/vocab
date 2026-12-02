# אוצר מילים

אפליקציית ווב אישית ללימוד אוצר מילים באנגלית בשיטת חזרה מרווחת (Leitner).
רצה על GitHub Pages, עובדת גם בלי אינטרנט, וההתקדמות נשמרת במכשיר.

- `index.html` – האפליקציה
- `words.json` – רשימת המילים למתקדמים: `[word, pos, hebrew, example, category, synonyms]`
- `words-basic.json` – רשימת המילים למתחילים: `[word, pos, hebrew, example, category, '', example_hebrew, tier]`
- לכל פרופיל התקדמות נפרדת במכשיר (`vocab.profiles`, `vocab.v1`, `vocab.p.<id>`)
- `sw.js`, `manifest.webmanifest`, `icons/` – התקנה כאפליקציה ועבודה אופליין
