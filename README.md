# Chance Verse

An interactive, cut-up / collage poetry web generator built with vanilla HTML, CSS, and JavaScript.

🔗 **Live Demo:** (https://kk9590.github.io/chance-verse/)  
📊 **Related Data Analysis Project:** [chance-verse-behavior-analysis](https://github.com/kk9590/chance-verse-behavior-analysis)

> *Note: The built-in lexicon generates poems in Chinese, while the interface controls (`GO`, `SET`, `SAVE`) are in English. Feel free to click **GO** and click on word tiles to test the locking and regeneration mechanics.*

---

## Features & Interaction Design

- **Random Collage Generation (`GO`)**: Assembles poetic lines from categorized Chinese word banks (`nouns`, `verbs`, `adjectives`, `adverbs`, `titles`, and `highlights`), applying subtle random rotation angles to each tile to mimic physical cut-up poetry.
- **Granular Constraint Locking (`📌` & `🔒`)**:
  - **Word-level lock**: Click any individual word tile to pin/unpin it.
  - **Line-level lock**: Click the `🔒` icon at the end of a row to lock the entire line.
  - Subsequent `GO` clicks preserve locked elements while regenerating unlocked slots without duplicate words.
- **Structural Templates (`SET`)**:
  - **Mode A**: 4 lines × 2 slots (`noun + verb`)
  - **Mode B**: 2 lines × 4 slots (`noun + verb + adjective + noun`)
  - **Mode C**: 2 lines × 3 slots (`noun + adverb + adjective`)
  - **Extra Toggles**: Optional `Title` header and `Highlight` closing line.
- **Export & Built-in Event Logging (`SAVE`)**:
  - Export generated poems as PNG images (`html2canvas`) or copy plain text.
  - Automatically records granular user interaction events (`generate_start`, `generate_complete`, `lock_word`, `unlock_word`, `mode_change`, `export_image`, etc.) with timestamps and global state snapshots in `localStorage`, exportable as JSON (`user_actions_log.json` and `poem_logs.json`) for downstream behavioral analysis.

## File Structure

- `index.html` — Page layout, control panels (`GO`, `SET`, `SAVE`), and poem container.
- `style.css` — Minimalist dark-mode styling, word-tile appearance, and lock indicators.
- `words.js` — Categorized lexical arrays for different poetic templates.
- `main.js` — Template generation logic, word/line locking state management, image export, and JSON interaction logging.
