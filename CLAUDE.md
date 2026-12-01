# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A World Cargo data dashboard ("Painel de Dados · World Cargo"), shipped as **one self-contained HTML file**: `painel_dados_world_cargo.html`. There is no build system, package manager, linter or test suite. To run it, open the file in a browser:

```powershell
Start-Process .\painel_dados_world_cargo.html
```

Not a git repository. The folder lives on OneDrive.

## Files

- `painel_dados_world_cargo.html` (~650 KB): the whole app. Everything is inlined, and it makes no CDN requests:
  - Poppins fonts as base64 `@font-face` data URIs inside `<style>`
  - `<script>` #1: d3 v7.9.2 (minified, vendored)
  - `<script>` #2: topojson-client v3.1.0 (minified, vendored)
  - `<script>` #3: the app code (`"use strict"`), which begins with the large `const WORLD = {...}` TopoJSON world map (country ids are ISO numeric codes), then `const RAW = [...]`, `I18N`, and the rendering logic.
- `drinks.csv`: source data (FiveThirtyEight / WHO): `country, beer_servings, spirit_servings, wine_servings, total_litres_of_pure_alcohol`. **The HTML does not read this file at runtime.** The data is copied into `RAW` as `[name EN, ISO2, ISO numeric, beer, spirits, wine, litres]`, and the ISO numeric code joins each row to `WORLD`. If the CSV changes, regenerate `RAW` by hand.
- `api_ibge.txt.txt`: empty.

## App architecture

There are two tabs (`.tab[data-view]`): `alc` and `nom`.

- **Consumo de álcool (`#v-alc`)**: drink-type filter, KPI cards (`kAvg`, `kTop`, `kZero`), a d3 choropleth map with zoom (`#map`, `zin`/`zout`/`zrst`, legend `lgMin`/`lgBar`/`lgMax`), a Top 10 ranking, and Pearson correlation of each drink type against litres of pure alcohol (an `r` list plus a scatter plot with r and R², and a generated insight sentence).
- **Nomes IBGE (`#v-nom`)**: live `fetch` to `https://servicodados.ibge.gov.br/api/v2/censos/nomes/` (Censo 2010, births per decade). It searches as the user types and can compare up to 5 names (chips and line chart). This is the only network dependency, and it shows an error message when offline.

All UI strings go through the `I18N` object (`pt` and others) and are bound with `data-i` attributes. Add new text to every language in `I18N` rather than hard-coding it in the markup.

## Editing notes

- The file is UTF-8 and the UI is in Portuguese (pt-BR). Windows PowerShell 5.1 `Get-Content` without `-Encoding UTF8` shows mojibake (`Ã¡`). That is a display issue, not file corruption, so never "fix" it by rewriting the text.
- Most of the file is vendored libraries and embedded map and font data. To find the app logic, search for `const RAW`, `I18N` or element ids rather than reading from the top.
- Keep it a single offline file: inline any new assets instead of linking to them.
- For World Cargo visual styling, use the `identidade-visual-world-cargo` skill.
- To format the exported PDF or switch it to a seasonal theme, use the project skill `.claude/skills/formatar-pdf-painel`. It edits only the `/* PDF-THEME */` block in the HTML, and the themes live in `temas/`.
