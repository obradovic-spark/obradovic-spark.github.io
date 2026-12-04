<div class="pipeline-stages" role="list">
  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Read CSV</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">as_processing_trial()</tt>: reads a raw Pavlovia CSV and returns one row per object press, with the vignette and the array</li>
    </ul>
  </section>

  <span class="pipeline-stage-arrow" aria-hidden="true">→</span>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Extract information</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">as_score_trial()</tt>: keeps the last press on each object and labels it Selected, Not Selected, All Selected, or None Selected</li>
      <li><tt class="pipeline-fn">recode_invalid_to_missing()</tt>: sets a vignette to missing when fewer than 60 percent of its responses are valid</li>
    </ul>
  </section>

  <span class="pipeline-stage-arrow" aria-hidden="true">→</span>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Compute composite metrics</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">as_make_wide()</tt>: one column per object. This pipeline does not average the labels into a total score</li>
    </ul>
  </section>
</div>
