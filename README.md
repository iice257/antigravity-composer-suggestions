# Antigravity Composer Suggested Replies (`Tab` to Accept)

Interactive prototype, demo recording, and engineering RFC proposing **Tab-to-accept predicted next replies** inside Google Antigravity's composer.

## What's Included

- **Interactive Prototype (`index.html`)** — Realistic Antigravity 2.0 UI & floating pill composer with:
  - Inline `--placeholder` ghost replies + quiet `Tab · 1/N` badge
  - `Tab` / `ArrowRight` full accept (never auto-submits; `Enter` sends)
  - `Ctrl+ArrowRight` / `Alt+ArrowRight` word-by-word accept
  - Case-insensitive prefix trimming while typing
  - `Alt+]` / `Alt+[` candidate cycling across configurable `1..N` suggestions (`maxSuggestions`, `1..5`)
  - `Escape` turn dismissal + high-precision suppression when a turn cleanly finishes
  - Autoplay loop + full live Interactive mode, Dark/Light presets, and `Ctrl+Shift+H` clean recording frame
- **Engineering RFC ([RFC-composer-tab-suggestions.md](RFC-composer-tab-suggestions.md))** — Complete UX state machine, async post-turn `flash_lite` predictor budget (~`\$0.00002`/turn, 0 ms added to turn completion), and open `StopHookResult` / `product.v1.ConversationService` extensions.
- **Demo Video (`antigravity-tab-suggestions-demo.mp4`)** — 11-second `1280×720` H.264 walkthrough.

## Local Preview

```bash
python -m http.server 8765 --bind 127.0.0.1
```

Open `http://127.0.0.1:8765/` in your browser.
