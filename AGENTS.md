## Cursor Cloud specific instructions

This repository is a **static data repository** containing an archived snapshot of the Chinese AIGC algorithm registration listing from [chinaailist.com](https://chinaailist.com/). There is no build system, no package manager, no tests, and no linting configuration.

### Repository contents

- `README.md` — Brief description of the dataset
- `中国境内深度合成服务算法(AIGC)备案清单（截止自2024年10月） (2).html` — Self-contained HTML page listing 2,428 registered AIGC algorithms
- `js_files/` — Cached Google Fonts CSS and Google Tag Manager JS

### Running locally

Serve the static files with Python's built-in HTTP server:

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080/ in a browser and click the HTML file.

### Known caveat

The HTML file references assets from `./dd_files/` but the actual files are in `./js_files/`. To load fonts/analytics locally, create a symlink:

```bash
ln -sf js_files dd_files
```

This symlink is not tracked in git. The core page content (table data, search) works without it — only Google Fonts and analytics are affected.

### No lint/test/build

There are no lint, test, or build commands for this repository. The content is purely static HTML.
