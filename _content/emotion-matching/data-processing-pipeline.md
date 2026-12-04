<div class="pipeline-stages" role="list">
  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Read CSV</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">emt_process_trial()</tt>: Reads a raw Pavlovia CSV, starts at <tt>emt_introSlide.started</tt>, and stops at <tt>EMT_loop.ran</tt> when that marker is present.</li>
    </ul>
  </section>

  <span class="pipeline-stage-arrow" aria-hidden="true">→</span>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Compute composite metrics</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">emt_process_comp()</tt>: One column for each practice response, one column for each of the twelve test items, and the mean of those twelve when all twelve are present</li>
    </ul>
  </section>
</div>
