# Peta Misi & Ruang Tulis

Peta Misi is a static web app, and **Ruang Tulis** is its mobile-first notes and journal companion at `/notes/`. Both are plain HTML, CSS, and JavaScript and can be hosted on GitHub Pages without a build step.

On Peta Misi, the map's add button offers progress nodes and text-only mind-map nodes. Text nodes support parent-child structure and visual links, but do not count toward progress, checks, or XP; free-form map annotations remain available separately.

The map-side mascot Eriri can be dragged around the map and provides local reminders and conversational chat about progress, calendar, journals, finances, notes, and app settings. Eriri combines instant local answers with Gemini analysis when the Gemini API key is enabled; the relevant app snapshot is sent to Gemini only for the current AI chat request. Gemini models are discovered from the API and refreshed automatically so retired model IDs do not break chat. The original vector avatar changes expression with the conversation, and reminder badges use a gold status color instead of red.

## Ruang Tulis

Open `notes/index.html` locally or visit `/peta-misi/notes/` on the deployed site. Use the bottom navigation to switch between notes, journal entries, search, and data settings. Create a note from a template or the + button; use the editor toolbar and paper controls to format and personalize it.

Features include rich-text formatting, headings, lists and checklists, quotes, code, tables, links and images; folders, tags, favorites, search, autosave, paper styles, font and cover color settings, dark mode, JSON backup/restore, Markdown export, and browser print-to-PDF.

Fullscreen controls are available on Peta Misi and Ruang Tulis. Peta Misi uses the browser Fullscreen API where supported and falls back to an immersive focus view; Ruang Tulis uses the browser API and reports when the browser does not support it.

## Data and offline use

- Notes and settings stay in this browser on this device. IndexedDB is preferred; localStorage is used if IndexedDB is unavailable. Data is not uploaded or synchronized.
- Clearing site data or changing browsers/devices can remove or leave notes behind. Export JSON backups regularly and keep them somewhere safe.
- The service worker caches the app shell after the first successful online load. Offline availability requires a secure context (HTTPS, as on GitHub Pages) and a browser that supports service workers.
- DOCX export is not included to keep the app dependency-free. Use Markdown or print to PDF instead.
- Images are embedded in notes as data URLs and are limited to 5 MB per image; large images can consume browser storage quickly.

## Development

No dependencies or build step are needed. Serve the repository root over HTTP for local testing, for example with `python3 -m http.server`, then open `/notes/`. The service worker does not register when opened with `file://`.
