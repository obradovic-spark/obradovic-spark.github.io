<div class="pipeline-stages" role="list">
  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Read CSV</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">chicken_process_trial()</tt>: Reads a raw Pavlovia CSV and returns one row per puzzle attempt, with the paths and the solution flags</li>
    </ul>
  </section>

  <span class="pipeline-stage-arrow" aria-hidden="true">→</span>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Extract information</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">restructure_chicken()</tt>: Expands each attempt into one row per step on the grid</li>
    </ul>
  </section>

  <span class="pipeline-stage-arrow" aria-hidden="true">→</span>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Compute composite metrics</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">cps_process_comp()</tt>: Scores each attempt as Failed to Solve, Solved Inefficiently, or Solved Efficiently, and keeps the time on that attempt</li>
    </ul>
  </section>
</div>
