# Schurco PDF Editor

In-browser PDF editor (markups, page tools, redaction, crop, export) that never uploads files.

- **Work / personal:** Work (Schurco Slurry)
- **Port:** 8094
- **Start:** `python -m http.server 8094 --bind 127.0.0.1` (or the `schurco-pdf-editor` entry in `.claude\launch.json`), then open http://127.0.0.1:8094/
- **GitHub:** https://github.com/Lallix/schurco-pdf-editor (public — never commit secrets or sample documents)
- **Stack:** Static HTML / JavaScript ES modules PWA (no build step), pdf.js, pdf-lib, ExcelJS and docx bundled locally in `js\`
- **Non-code files:** `_files\` (create `docs\`, `data\`, `design\`, `archive\` as needed). Synced by OneDrive, gitignored.

## Rules
- Only work inside this folder. Never start another app's server.
- Use relative paths only. This folder is opened on two PCs with different Windows usernames (`GideonV` and `lalli`).

## Previous discussions
Before starting work, read `_files\docs\claude-history\HANDOVER.md`: where the build stands, key decisions, and open questions from earlier Claude sessions. The full past conversations are in the same folder; search them when you need detail.
- **Keep the handover current.** Before the session ends (or when the user says they're stopping), update `_files\docs\claude-history\HANDOVER.md`: where the build stands, decisions made, open questions, next steps, and its "Last updated" date. It is how the other PC picks up where this one stopped; chats and memory don't sync between PCs.
- `C:\Code\Work\...` / `C:\Code\Personal\...` and the matching OneDrive path are the same folder (a junction). Both paths are current.
