<div class="pipeline-stages" role="list">
  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Read CSV</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">cp_process_trial()</tt>: reads a raw Pavlovia CSV and returns one row per question or replay <!-- , or asterisk press --></li>
    </ul>
  </section>

  <span class="pipeline-stage-arrow" aria-hidden="true">→</span>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Compute composite metrics</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">cp_process_comp()</tt>: one column per test question from the challenge flag, and the mean of those six when all six are present</li>
    </ul>
  </section>
</div>
