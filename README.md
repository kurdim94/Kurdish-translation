# KURDO — Badini (Northern Kurdish) Translator

KURDO is a single self-contained HTML file that translates **bidirectionally** between **Badini (Northern Kurdish)** and **20 world languages**, plus Kurmanji and Sorani.

## How to run
Just open `kurdo-translator.html` in any modern web browser. No installation, no build step, no API key.

## How it works (hybrid engine)
- **Offline core:** A built-in Badini ↔ Kurmanji (`kmr`) bridge dictionary (860+ entries) plus the Badini `w → v` phonological rule. This works with **no internet**.
- **Online engine:** A free, keyless translation API (MyMemory by default, LibreTranslate swappable in `API_CONFIG`) handles Kurmanji ↔ the 20 world languages. This step **requires an internet connection**.
- The pipeline always routes Kurdish content through Kurmanji (`kmr`).

> Note: KURDO is **not** 100% offline. Badini ↔ Kurmanji and previously cached results work offline; translation to/from the 20 world languages needs internet.

## Features
- 22 languages, bidirectional, with a flip/swap-direction button
- Real-time translation as you type (debounced)
- Add / edit / delete your own dictionary entries, saved in your browser via `localStorage`
- Translation caching for speed and partial offline reuse
- Responsive dark-mode dashboard with RTL/LTR support and clear error handling

## Languages
English, Arabic, Turkish, Persian, Sorani (Central Kurdish), German, French, Spanish, Italian, Russian, Dutch, Swedish, Greek, Hebrew, Hindi, Urdu, Chinese, Japanese, Korean, Portuguese — plus Badini and Kurmanji (Northern Kurdish).

## Customize the dictionary
Open the **Dictionary** tab to add your own Badini ↔ Kurmanji words and phrases. Your entries override the built-in seed dictionary and improve every translation. The built-in dictionary is a best-effort, community-correctable dataset.
