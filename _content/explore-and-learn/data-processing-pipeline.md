<div class="pipeline-stages" role="list">
  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Read CSV</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">el_process_trial()</tt>: reads a raw Pavlovia CSV and returns one row per topic, fact, and next choice</li>
    </ul>
  </section>

  <span class="pipeline-stage-arrow" aria-hidden="true">→</span>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Compute composite metrics</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">el_process_comp()</tt>: play time, counts of each kind of choice, and counts for each topic and subtopic</li>
    </ul>
  </section>
</div>
