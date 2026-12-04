<div class="pipeline-stages" role="list">
  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Read CSV</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">wm_process_trial()</tt>: Reads a raw Pavlovia CSV and keeps the Memory Game rows</li>
    </ul>
  </section>

  <span class="pipeline-stage-arrow" aria-hidden="true">→</span>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Extract information</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">wm_assign_data_type()</tt>: Marks each row as a trial, a tap, <!-- an asterisk press, --> a quit press, or a tap to leave out</li>
      <li><tt class="pipeline-fn">wm_trial_data()</tt>: Numbers the trials and lines each tap up with its place in the target sequence</li>
    </ul>
  </section>

  <span class="pipeline-stage-arrow" aria-hidden="true">→</span>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Compute composite metrics</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">wm_trial_score()</tt>: 1 when a finished sequence matches the target, and 1 when a single tap matches its place</li>
      <li><tt class="pipeline-fn">wm_comp_data()</tt>: Practice counts and the number of correct forward and backward test trials</li>
    </ul>
  </section>
</div>
