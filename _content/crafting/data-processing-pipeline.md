<div class="pipeline-stages" role="list">
  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Read CSV</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">crafting_process_csv()</tt>: Reads a raw Pavlovia CSV and returns one row per object selection, with the creation and the exit presses</li>
    </ul>
  </section>

  <span class="pipeline-stage-arrow" aria-hidden="true">→</span>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Extract information</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">cr_restructure_trial()</tt>: Puts the two selections of a trial on one row <!-- . A session closed from the asterisk menu is left out --></li>
    </ul>
  </section>

  <span class="pipeline-stage-arrow" aria-hidden="true">→</span>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Compute composite metrics</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">cr_process_comp()</tt>: Number of unique creations, number of duplicates, and the trial of the first duplicate</li>
    </ul>
  </section>
</div>
