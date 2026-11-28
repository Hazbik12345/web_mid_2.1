# AGENTS.md — instructions for AI assistants

This file tells any AI assistant (GitHub Copilot, Claude, ChatGPT…) how to help with this project. Every team member uses these rules when working with AI.

## Project context

- **Project:** PromptCraft, an AI literacy trainer for students (PED 379 — Web Programming, Midterm 2).
- **Idea:** the user enters a weak English prompt. The app sends it to the Google Gemini REST API, which finds the vague and topic keywords and suggests stronger words. The user clicks suggestions to build an improved prompt.
- **Team:** 3 students. Every student must be able to explain and modify every line in an oral defense. Help us learn; do not just hand us solutions.

## Hard technical rules

- Use only standard HTML5, CSS3 and vanilla ES6+ JavaScript.
- No React, Vue, Bootstrap, Tailwind, jQuery or any other framework or library.
- No npm packages and no build tools.
- Keep the file structure exactly as is: `index.html`, `styles.css`, `app.js`, `config.example.js`, `README.md`, `AGENTS.md`, `assets/images/`. Do not add extra files to the repository. (`config.js` exists only locally and is git-ignored.)
- Put all styles in `styles.css`. No inline `style=""` and no `<style>` blocks in HTML.
- Use semantic HTML: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`. Every form control has a `<label for="…">` that matches its `id`. Every meaningful image has a descriptive `alt`.
- Lay out with Flexbox or CSS Grid. Keep at least one mobile media query.
- Use `addEventListener` only. Never use inline handlers like `onclick=""` or `onsubmit=""`.
- Form submission must be intercepted with `event.preventDefault()`.
- Validation (section 1) never inserts user text with `innerHTML`; messages use `textContent`.
- If JavaScript changes the textarea value (for example, a suggestion chip is clicked), dispatch an `input` event afterwards so the counter, rule chips and highlighting update:
  `promptInput.value = newText; promptInput.dispatchEvent(new Event("input"));`
- Talk to the API with `fetch()` + `async/await` + `try/catch`, parse the response with `response.json()`, and always check `response.ok`. The model's answer is a JSON string, so it is parsed a second time with `JSON.parse()` and checked by `toGroups()` before it is shown.
- Show five visible states: idle, loading, success, empty, error.
- The API code (section 9) stays inside its IIFE so it adds no global names.
- Insert API data with `textContent` / `createElement`, never `innerHTML`.
- The app must run with no syntax errors and no unhandled console errors.

## Security rules

- Never put API keys, tokens or passwords in code, comments, commits or examples.
- The Gemini key lives only in `config.js`, which is git-ignored. `config.example.js` is committed with an empty key. Never print, paste or log a real key, and never ask us to paste it into a chat.
- Send the key in the `x-goog-api-key` header, never in the URL.
- Before suggesting a commit, remind us to run `git status` (config.js must not be listed) and `git grep -nE "AIza[0-9A-Za-z_-]{35}|AQ.[0-9A-Za-z_-]{30,}"`.
- `config.js` must not be included in the Moodle zip. Do not deploy a copy that contains a key.
- `.env` files are git-ignored and must never be committed. A browser cannot read `.env` without a build tool, so we do not use one.

## Code style

Every source file starts with this header, using the comment syntax of its file type:

```
Student Names: Aibek Bolatbekuly, Kainar Koshentay, Khamza Ryskul
Student IDs: 240116030, 240116032, 240116080
Course: PED 379 — Web Programming
Section: [Section number]
Assignment: Midterm 2 Project
```

- 2-space indentation, `const`/`let` (never `var`), descriptive English names (`loadSuggestions`, not `ls`).
- Short comments that explain *why*, written for a student reader.
- Prefer simple, readable code over clever one-liners. We have to explain it out loud.

## Shared contract between sections

**Section 1 → Section 2 (validation to API).** Section 1 (`app.js`, validation) never calls the API itself. When the form is valid, it dispatches a custom event:

```js
document.dispatchEvent(new CustomEvent("prompt:valid", {
  detail: { prompt, goal, mode }   // prompt is trimmed, spaces normalized
}));
```

Section 2 (`app.js`, API) listens for it and starts the request:

```js
document.addEventListener("prompt:valid", (event) => {
  const { prompt, goal, mode } = event.detail;
  runAnalysis(prompt, goal, mode);
});
```

- `mode` is `'synonyms'`, `'related'` or `'both'` (these are the `value` attributes of the radio buttons).
- `goal` is `'study'`, `'work'` or `'creative'` (the `value` of the select).
- Section 1 also dispatches `prompt:cleared` when the Clear button is pressed. Section 2 cancels any running request and shows the idle state.
- In `app.js`, "Section 1" means sections 1–8 (validation) and "Section 2" means section 9 (API).

**Required element IDs / attributes in `index.html`** (do not rename without updating both HTML and JS):

| Used by | Element |
|---|---|
| Section 1 (validation) | `#prompt-form`, `#prompt-input`, `#prompt-highlight`, `#goal-select`, `#word-counter`, `#clear-btn`, `#form-message`, `#submit-btn` |
| Section 1 (validation) | radio buttons with `name="mode"` and values `synonyms` / `related` / `both` |
| Section 1 (validation) | rule chips with `data-rule="min-words"`, `data-rule="no-profanity"`, `data-rule="no-symbols"` |
| Section 2 (API) | `#suggestions`, `#results-summary` |
| Section 2 (API) | `#state-idle`, `#state-loading`, `#state-success`, `#state-empty`, `#state-error` |
| Section 2 (API) | `#xray`, `#strength-score`, `#strength-was`, `#improved-prompt`, `#copy-btn`, `#edit-btn`, `#empty-text` |
| Section 2 (API) | `#error-text`, `#retry-btn` |

**CSS classes set by JavaScript** (Participant 1 must style them): `.is-invalid`, `.is-valid`, `.form-message--error`, `.form-message--success`, `.is-ok`, `.is-bad`, `.is-error`, and the `[hidden]` attribute.

## How the AI should answer

- Explain what the code does and why, in plain language, before or after showing it.
- For bugs, point to the cause and the line first, then suggest the fix.
- Keep changes small and focused on the file and section we are working on.
- If a request conflicts with these rules, say so instead of breaking them.

## Prompt log

We record the main prompts we gave to AI tools here. This supports the AI disclosure in README.md.

| Date | Member | Tool | Prompt (short) | Used for |
|---|---|---|---|---|
| 2026-11-23 | Khamza Ryskul | Claude | "Design a website for PromptCraft (dark, terminal style), then a brighter version, then a calmer version, in English" | Design mockups and states |
| 2026-11-28 | Khamza Ryskul | Claude | "Help with part 3: Datamuse fetch with async/await, try/catch, four states, README and AGENTS" | First API section of `app.js`, docs draft |
| 2026-11-28 | Khamza Ryskul | Claude | "Switch part 3 to the Google Gemini API; keep the key out of git" | Gemini version of the API section, `config.example.js` idea |
| 2026-11-28 | Khamza Ryskul | Claude Code (VS Code) | "Go all over my project, check it satisfies all requirements and my part; prepare a key file for Gemini" | Requirements check, file renames, section 9 of `app.js`, `config.js` setup, README/AGENTS update, automated state tests |
| 2026-11-28 | Kainar Koshentay | Claude | "Part 2: write JS for form validation (preventDefault, min 3 words, forbidden symbols, profanity, custom error/success messages) following the Midterm 2 requirements and the design" | Section 1 of `app.js` (validation) |
| 2026-11-28 | Kainar Koshentay | Claude | "Make a test index.html and styles.css, highlight forbidden symbols in the textarea, write defense Q&A" | Test page, highlight overlay, defense preparation |
| 2026-11-28 | Kainar Koshentay | Claude | "Where do we put the API key?" / "Check our README and AGENTS.md against my JS" | Security explanation, docs consistency |