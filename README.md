# PromptCraft — AI literacy trainer

**Course:** PED 379 — Web Programming · **Assignment:** Midterm 2 Project · **Section:** 05P

PromptCraft is a student web app that teaches how to write better prompts for AI tools. You paste a weak draft prompt (for example, "explain photosynthesis simply for my biology test"). The app sends it to the Google Gemini REST API. Gemini finds the vague words and the topic words and suggests stronger alternatives for each one. Click the suggestions and the app builds an improved prompt that you can copy.

**Target users:** students who use ChatGPT, Claude, Copilot and similar tools for studying and want clearer, more specific answers.

- **Repository:** [github.com/Hazbik12345/web_mid_2.1](https://github.com/Hazbik12345/web_mid_2.1)
- **Design (Canva):** [canva.link/avh4v7a4lxtacf4](https://canva.link/avh4v7a4lxtacf4)
- **Live demo:** not deployed. A public GitHub Pages copy would show our API key to every visitor (see [Security](#security)), so the app is run locally with Live Server.

## Features

- **Prompt analysis form.** A labelled textarea, a goal select (study / work / creative) and a suggestion type (synonyms / related / both).
- **Client-side validation.**
  - Submission is intercepted with `event.preventDefault()`.
  - The prompt is required, needs at least 3 words, allows at most 300 characters, and must not contain profanity or the symbols `# $ % { } < >`.
  - A goal and a suggestion type must be chosen.
  - Error and success messages appear on the page.
  - Forbidden symbols are highlighted inside the textarea, and a live counter and rule chips show the state while you type.
  - Invalid data never reaches the API.
- **Live REST API data.** A `POST` request to Google Gemini with `fetch()` + `async/await`, JSON parsing and `try/catch`. If a model is busy, the request is sent again to a backup model.
- **Five visible states:**
  - **Idle:** "Your breakdown appears here".
  - **Loading:** spinner, "Analyzing your vocabulary…", and the submit button is disabled.
  - **Success:** Prompt X-ray, Prompt strength score, suggestion cards, Improved prompt.
  - **Empty:** "No improvements found" with tips, for example for `asdasd qwe zxc`.
  - **Error:** a specific message for a missing key, a rejected key, a missing model, the rate limit, a server error, a timeout, broken JSON or no connection, plus Retry and Edit buttons.
- **Prompt X-ray.** Vague words are marked pink and topic words blue.
- **Interactive chips.**
  - A *vague* chip replaces the word in the improved prompt. Click it again to undo.
  - A *topic* chip adds the term to "…, covering X and Y."
  - Each chosen chip adds +10 to the Prompt strength score.
- **Copy** the improved prompt with the Clipboard API.
- **Responsive layout.** Flexbox and Grid, with a mobile media query at `max-width: 600px`.

## Setup

No build step and no dependencies. You need a free Google Gemini API key.

1. Clone the repository:
   ```bash
   git clone https://github.com/Hazbik12345/web_mid_2.1.git
   cd web_mid_2.1
   ```
2. Get a key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey).
3. Copy `config.example.js` to a new file named **`config.js`** in the same folder. Paste your key between the quotes:
   ```js
   window.PROMPTCRAFT_CONFIG = { GEMINI_API_KEY: "your-key-here" };
   ```
   `config.js` is listed in `.gitignore`, so it is never committed.
4. Open `index.html` with the VS Code **Live Server** extension. An internet connection is needed.
5. Test the states:
   - a normal English prompt shows **success**;
   - `asdasd qwe zxc` shows **empty**;
   - DevTools → Network → **Offline**, then submit, shows **error**;
   - an empty key in `config.js` shows the **missing key** error.

Without `config.js`, the browser logs one 404 for that file. The page still works and shows the "No API key found" error state.

## Project structure

```
web_mid_2.1/
├── index.html          # semantic markup, form, five state containers
├── styles.css          # all styles (Flexbox/Grid, states, media query)
├── app.js              # sections 1–8: validation · section 9: Gemini API
├── config.example.js   # key template (committed, empty key)
├── config.js           # your real key (git-ignored, NOT in the repo or the Moodle zip)
├── README.md
├── AGENTS.md           # instructions for AI assistants used in this project
└── .gitignore
```

The design lives in Canva (link above), so the project has no image files. The logo is an inline SVG in `index.html`.

## How the two parts of `app.js` work together

1. **Validation (sections 1–8)** handles the form `submit` event, calls `event.preventDefault()` and runs `validatePrompt()`. Invalid data stops here and an error message is shown.
2. If the data is valid, validation dispatches a custom event `prompt:valid` with `{ prompt, goal, mode }`.
3. **API (section 9)** listens for it:
   ```js
   document.addEventListener("prompt:valid", (event) => {
     const { prompt, goal, mode } = event.detail;
     runAnalysis(prompt, goal, mode);
   });
   ```
   The API code never reads the form directly, so only validated data reaches Gemini.
4. The Clear button dispatches `prompt:cleared`. The API part then cancels any running request with `AbortController` and goes back to the idle state.
5. Section 9 is wrapped in an IIFE `(() => { … })();`, so its variable names cannot clash with section 1's global names.

## API information

| | |
|---|---|
| **API** | [Google Gemini API](https://ai.google.dev/gemini-api/docs), REST |
| **Endpoint** | `POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent` |
| **Models** | Tried in order: `gemini-3.5-flash-lite` → `gemini-flash-lite-latest` → `gemini-3.6-flash` → `gemini-3-flash-preview` |
| **Auth** | API key in the `x-goog-api-key` request header (not in the URL) |
| **Request body** | `{ "contents": [{ "parts": [{ "text": "<instruction + prompt>" }] }], "generationConfig": { "responseMimeType": "application/json" } }` |
| **Response** | JSON. The model's answer is a JSON string inside `candidates[0].content.parts[0].text` |
| **Model's JSON** | `{"baseScore": 35, "keywords": [{"word": "explain", "type": "vague", "suggestions": ["clarify", "describe"]}]}` |
| **Mode** | `synonyms` → only vague words · `related` → only topic words · `both` → both |
| **Limits** | Free tier with per-minute and per-day limits. Over the limit, the API returns HTTP 429 |

**Why several models?** On the free tier, Gemini often answers **HTTP 503 "This model is currently experiencing high demand"**. That is a temporary problem on Google's side, not in our code. When we tested on 2026-11-28, most `flash` models returned 503, while `gemini-3.5-flash-lite` answered. So the app tries the models in order. If one is busy (503/500/502/504), rate-limited (429), retired (404), too slow (more than 20 s) or returns broken JSON, the next one is tried automatically, and the loading state says "Gemini is busy — trying backup model 2 of 4…". The error state appears only if every model fails. A bad key (400/401/403) or no internet stops at once, because another model would fail the same way. To change the order or add a model, edit the `GEMINI_MODELS` array at the top of section 9.

The browser DevTools console shows a red "Failed to load resource: 503" line for every model that was busy. That line is the browser logging the network response, not a JavaScript error. Our code handles it and only logs `console.warn`.

How the app uses it (`app.js`, section 9):

- `runAnalysis()` is the main function:
  - if there is no key, it shows the error state without calling `fetch()`;
  - otherwise it shows loading, waits for `requestGemini()`, then shows success, empty or error;
  - an `AbortController` lets the Clear button cancel the running request.
- `requestGemini()` loops over `GEMINI_MODELS` and calls `requestModel()` for each one until one answers. `isRetryable()` decides whether to try the next model or stop.
- `requestModel()` sends one `POST` with a 20-second timeout and checks `response.ok`, because `fetch()` does not throw on 404 or 500. It then parses twice:
  1. `response.json()` reads the HTTP body;
  2. `JSON.parse()` reads the model's own JSON text.
- `toGroups()` does not trust the AI. It keeps only:
  - words that really appear in the prompt;
  - the type allowed by the chosen mode;
  - unique, non-empty suggestions (at most 6);
  - at most 4 keywords.
  If nothing is left, the empty state is shown.
- `messageForStatus()` turns 400/401/403, 404, 408 (our timeout), 429 and 5xx into messages the user can act on. The catch block in `runAnalysis()` also handles `SyntaxError` (bad JSON) and `TypeError` (no network).
- `renderXray()`, `renderCards()` and `updateImproved()` build everything with `createElement` and `textContent`, never `innerHTML`. Text from the user or the AI can therefore never inject HTML.

## Security

- **The real key is never committed.**
  - It lives only in `config.js`, which is in `.gitignore`.
  - `config.example.js` is committed with an empty key.
  - `.env` files are also git-ignored.
- **Why not `.env`?** A browser cannot read `.env` files. That needs Node.js or a build tool, and the assignment allows neither. A git-ignored JavaScript config file is the standard no-build alternative.
- **Checks before every push:**
  ```bash
  git status
  # → config.js must NOT be listed

  git grep -nE "AIza[0-9A-Za-z_-]{35}|AQ\.[0-9A-Za-z_-]{30,}"
  # → searches the files for a real Google key (AIza… or AQ.…); must find nothing

  git log -p | grep -E "AIza[0-9A-Za-z_-]{35}|AQ\.[0-9A-Za-z_-]{30,}"
  # → searches the whole commit history; must find nothing
  ```
- **The Moodle zip is made without `config.js`.**
- **Known limitation:** any key used by front-end JavaScript can be seen by the person running the page (DevTools → Network). That is why we do not deploy a copy with a key. A production app would send the request through a small server-side proxy that keeps the key secret.
- User input and API data are inserted with `textContent` only, which protects against XSS.

## Team and roles

| Member | Student ID | Role | Main files |
|---|---|---|---|
| Aibek Bolatbekuly | 240116030 | Canva design, semantic HTML5, responsive CSS3 | `index.html`, `styles.css`, Canva |
| Kainar Koshentay | 240116032 | Form validation, event handling, UI messages | `app.js` (sections 1–8) |
| Khamza Ryskul | 240116080 | REST API integration, request states, security, documentation | `app.js` (section 9), `config.example.js`, `README.md`, `AGENTS.md` |

### Individual contributions (see commit history)

- **Aibek Bolatbekuly**, commits `039a889`, `59c7c73` (his HTML and CSS were uploaded in commits `6180878` and `9e1138e`):
  - Canva layout for desktop and mobile;
  - semantic page structure in `index.html` (header, nav, main, sections, footer, form with labels, five state containers);
  - all of `styles.css` (calm neo-brutalist theme, Flexbox/Grid, state styles, the 600px media query).
- **Kainar Koshentay**, commits `ce2b155`, `96318d4`, `8297a04`, `e87923c`:
  - `validatePrompt()` with all rules;
  - the `preventDefault` submit handler;
  - custom error and success messages with `aria-invalid`, `role="alert"` and `role="status"`;
  - the live counter, rule chips and the forbidden-symbol highlight overlay;
  - Ctrl+Enter to submit;
  - the `prompt:valid` and `prompt:cleared` events.
- **Khamza Ryskul**, commits `0874418`, `fe58a2f`, `18bbcf2`, `01f337c`, `56a84d3`, `746af4b`:
  - the first API version (Datamuse);
  - its replacement with the Google Gemini integration in section 9: `fetch`, the `response.ok` check, the two parse steps, timeout, automatic fallback between models when Gemini is busy (503), error messages, the five-state switching, X-ray, chips, improved prompt, Copy, Retry and Edit;
  - key handling (`config.example.js`, `.gitignore`);
  - README and AGENTS.

All members tested the app and prepared for the defense together.

## AI assistance disclosure

We used AI assistants during this project. Everything they produced was reviewed, tested and edited by us. Every member can explain and modify each part of the code.

| Area | AI tool | What the AI did | What we did ourselves |
|---|---|---|---|
| Planning | Claude (Anthropic) | Suggested the split of tasks between three members and a requirements checklist | Chose the project idea, agreed on roles, adjusted the plan |
| Design | Claude (Anthropic) | Generated several design concepts and mockups (desktop, mobile, form and API states) that we used as reference | Chose the final direction, asked for changes (colors, fonts, language), recreated the design in Canva |
| Coding — validation (`app.js` sections 1–8) | Claude (Anthropic) | Drafted `validatePrompt()`, error and success rendering, the counter, the rule chips, the symbol-highlight overlay, and a test `index.html` / `styles.css` | Kainar Koshentay read and understood every function and tested all cases in the browser: short prompt, empty, symbols, profanity, 300+ characters, no goal, valid prompt, Clear |
| Coding — API (`app.js` section 9) | Claude (claude.ai and Claude Code in VS Code) | Drafted the first Datamuse version, then the Gemini version: request, error handling, state switching, chip logic, and an automated test with a simulated browser and fake API answers for every state | Khamza Ryskul chose Gemini, created the key, read and understood every function, tested every state in Live Server with the real key (success, empty, Offline, missing key, Retry, Clear, Edit, Copy) |
| Project check | Claude Code (VS Code) | Checked the project against the assignment requirements; renamed `index-2.html` / `styles-2.css`; added the `config.js` key setup; updated the page wording and the missing textarea error style | Reviewed every change before committing |
| Documentation | Claude (Anthropic) | Drafted the structure and text of README.md and AGENTS.md | Filled in our names, roles and links, and checked every statement |

The instructions we gave to AI tools are recorded in [AGENTS.md](AGENTS.md).
