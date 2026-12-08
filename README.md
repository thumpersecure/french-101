# French 101

**Learn French by speaking** — listen, repeat out loud, and get your pronunciation scored. A free interactive beginner course that lives in a single page.

[Open the course →](https://thumpersecure.github.io/french-101/)

![French 101 — Paris enamel street plaque](og.png)

## What it is

French 101 is a browser-based French I course shaped like a Paris métro line. Each chapter is a station. You practice daily with audio from your device’s French voice, then speak back into the mic for an instant score.

Two modes:

| Mode | For | Session |
| --- | --- | --- |
| **Easy Start** | Getting a habit going | ~10 minutes · fewer new words |
| **Learn More** | Digging into full chapters | Larger reviews, conjugations, sound drills |

Progress, streaks, and spaced-repetition schedules stay in your browser — no account required.

## What’s inside

- **8 chapters** from greetings through food (*Entrée en scène* → *À table*)
- Vocabulary with gender tags, phrases, and conjugations
- Speaking practice scored with the Web Speech API
- Listening drills, dictation, sentence building, and gender quizzes
- Minimal-pair sound training (*u* / *ou*, nasals, *il* / *ils*, …)
- Chapter dialogues for meaning-focused listening
- Dark / light theme and mobile-friendly layout

## Run it locally

No build step. Open the file, or serve the folder:

```bash
# Option A — open directly
open index.html

# Option B — any static server
python3 -m http.server 8080
# then visit http://localhost:8080
```

Speaking scores work best in **Chrome, Edge, or Safari** with microphone permission. Audio uses the French voice installed on your device.

## Course lineage

Content follows [MIT OpenCourseWare 21G.301 French I, Fall 2004](https://ocw.mit.edu/courses/21g-301-french-i-fall-2004/) (Laura Ceia-Minjares, Cathy Culot, Gilberte Furstenberg, Johann Sadock), licensed **CC BY-NC-SA 4.0**. Chapter order and topics come from the course calendar and the textbook *Parallèles*; vocabulary lists and drills were written for this page.

## Repo layout

```
.
├── index.html   # the whole app (UI + course data + practice engine)
├── og.png       # social preview image
└── .nojekyll    # keep GitHub Pages from running Jekyll
```

## License

Course content derived from MIT OCW under CC BY-NC-SA 4.0. See the footer on the live site for attribution.
