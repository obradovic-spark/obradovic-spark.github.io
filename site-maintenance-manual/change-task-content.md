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
- `_content/busy-board/variables-stored-short.md` — variables inventory under **Variables stored** (category dropdowns)
- `_content/busy-board/processed-data-short.md` — processed inventory under **Processed data** (category dropdowns with full `var-table--full` lists)
- `_content/busy-board/data-processing-pipeline.md` — dropdown body for **Data processing pipeline** (three-stage function overview)
- `_content/busy-board/variables-recorded-full.md` — legacy full variables page at `/<task>/variables/` (optional)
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

## Variable inventories / data pipeline

Under **Variables stored** and **Processed data**:

- Category dropdowns in `variables-stored-short.md` and `processed-data-short.md` (Busy Board uses `var-group` panels; processed tables use the pink section column via `var-table--full`)

After **Performance metrics**:

- **Data processing pipeline** opens an in-page dropdown when `data-processing-pipeline.md` exists for the task (Busy Board); other tasks still open `/coming-soon/`

## Task trailer video link

Each task folder also has `task-trailer.md`. Put only the video URL on the first line (Vimeo or YouTube). Example:

```md
https://vimeo.com/442138273?fl=pl&fe=vl
```
