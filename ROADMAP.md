# Open PDF Studio Skill Package — ROADMAP

## Current Status: B0 — Bootstrap + Codebase Analysis

> Cross-technology skills for the open-pdf-studio application stack.
> Bridges: PDF.js ↔ pdf-lib, SolidJS ↔ Tauri 2, Tauri FS ↔ PDF bytes, i18next ↔ SolidJS.

| Phase | Description | Status | Skills |
|-------|-------------|--------|--------|
| B0 | Bootstrap + codebase analysis | IN PROGRESS | — |
| B1 | Research (from codebase) | NOT STARTED | — |
| B2 | Skill Creation | NOT STARTED | 0/~8 |
| B3 | Validation | NOT STARTED | — |
| B4 | Publication | NOT STARTED | — |

## Skill Inventory (preliminary): ~8 skills

| # | Skill | Boundary | Why Needed |
|---|-------|----------|-----------|
| 1 | pdfjs-pdflib-bridge | PDF.js ↔ pdf-lib | Rendering vs editing pipeline, annotation data flow |
| 2 | solidjs-tauri-bridge | SolidJS ↔ Tauri 2 | Signals → invoke(), events, state sync across IPC |
| 3 | tauri-pdf-filesystem | Tauri FS ↔ PDF bytes | File dialog → read → edit → save pipeline |
| 4 | solidjs-i18next-bridge | SolidJS ↔ i18next | Reactive translations, language switching |
| 5 | vite-tauri-dev | Vite ↔ Tauri dev | HMR, dev/build config, environment handling |
| 6 | pdf-annotation-pipeline | Full pipeline | Open → render → annotate → save end-to-end |
| 7 | errors-pdf-corruption | PDF boundaries | PDF corruption after save/edit cycles |
| 8 | solidjs-stores-patterns | SolidJS stores ↔ App state | Store patterns specific to this app's architecture |

## Target Application
- **Repo**: https://github.com/OpenAEC-Foundation/open-pdf-studio
- **Stack**: Tauri 2.10 + SolidJS 1.9 + Vite 7.3 + pdf-lib 1.17 + PDF.js 5.4 + i18next 25.x
- **Version**: 1.33.0

## Dependent Skill Packages
| Package | Skills | Provides |
|---------|--------|----------|
| Tauri-2-Claude-Skill-Package | 27 | Tauri 2 single-tech skills |
| SolidJS-Claude-Skill-Package | 16 | SolidJS single-tech skills |
| Vite-Claude-Skill-Package | 22 | Vite single-tech skills |
| pdf-lib-Claude-Skill-Package | 17 | pdf-lib single-tech skills |
| PDFjs-Claude-Skill-Package | 15 | PDF.js single-tech skills |
| Fluent-i18n-Claude-Skill-Package | 16 | i18next/Fluent skills |
