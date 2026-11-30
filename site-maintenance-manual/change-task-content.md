# Editing task content

Edit the markdown files under **`_content/<task-name>/`**.

Examples:

- `_content/busy-board/task-description.md`
- `_content/busy-board/task-description2.md`
- `_content/busy-board/what-the-child-does.md`
- `_content/busy-board/set-display.md` — HTML (or markdown) that shows task display illustrations; busy board uses a 2x2 contingency matrix
- `_content/busy-board/task-trailer.md`
- `_content/busy-board/some-results.md` — markdown list of key findings (one sentence per bullet)
- `_content/busy-board/task-validation.md`
- `_content/busy-board/subcomponent-measured.md` — bullet list shown under **Target construct** at the end of **Task coverage**
- `_content/busy-board/variables-stored-short.md` — short raw-variable list under **Variables stored** (two-column `var-table`)
- `_content/busy-board/variables-stored-short.md` — variables inventory under **Variables stored** (subsection dropdowns on Busy Board)
- `_content/busy-board/processed-data-short.md` — short processed-variable list under **Processed data**
- `_content/busy-board/processed-data-full.md` — full processed inventory in the in-page dropdown under **Processed data**
- `_content/busy-board/variables-recorded-full.md` — legacy full variables page at `/<task>/variables/` (optional; main UI now uses the in-page dropdowns)
- `_content/busy-board/performance-metrics.md`
- `_content/busy-board/ages.md`
- `_content/busy-board/languages.md`
- `_content/busy-board/publications.md`

## Display images (`set-display.md`)

`set-display.md` is rendered under **What the child sees and does**. It can be plain markdown or HTML (with Liquid).

**Important:** image files used by the site must live under **`assets/images/<task>/`**, not under `_content/`. See [task-display-images.md](task-display-images.md).

## Shared text (all tasks)

Text shared across every task lives in **`_content/shared-text/`**:

- `variables-1.md` — intro above **Variables stored** (raw CSV / filename)
- `processed-1.md` — intro above **Processed data**

## Full variable list / data pipeline

Under **Variables stored** and **Processed data**:

- A short list (`*-short.md`) plus an in-page dropdown full inventory (`*-full.md`), same open/close pattern as the Busy Board Form A/B panels

After **Performance metrics**:

- **Data processing pipeline** still opens `/coming-soon/` until a real destination exists

## Task trailer video link

Each task folder also has `task-trailer.md`. Put only the video URL on the first line (Vimeo or YouTube). Example:

```md
https://vimeo.com/442138273?fl=pl&fe=vl
```
