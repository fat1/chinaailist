# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **static HTML archive** of [chinaailist.com](https://chinaailist.com/) — a Chinese-language reference page listing China's registered deep synthesis (AIGC) algorithms. There is no build system, no package manager, no test framework, and no backend.

### Running the application

Serve the files locally with Python's built-in HTTP server:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/` in Chrome and click the HTML file to view it.

### Key caveats

- The HTML filename contains Chinese characters and spaces. When referencing it in shell commands, URL-encode or quote it.
- The page tries to fetch external data (Google Tag Manager, Google Fonts) at load time. In network-restricted environments this may show a red "加载数据时出错" banner, but the static table content still renders correctly from the embedded HTML.
- There are **no lint, test, or build commands** for this repository — it is purely static content.
