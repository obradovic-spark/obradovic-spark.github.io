<div class="pipeline-stages" role="list">
  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Read CSV</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">cst_process_trial()</tt>: reads a raw Pavlovia CSV, keeps the <tt>cst</tt> rows when the file mixes several tasks, and joins the scoring key on the situation number and the chosen place. A file with no situation number left is skipped.</li>
    </ul>
  </section>

  <span class="pipeline-stage-arrow" aria-hidden="true">→</span>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Compute composite metrics</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">cst_process_wide()</tt>: one column per situation from the answer text, with situations 11 and 12 renamed <tt>act_response_1</tt> and <tt>act_response_2</tt></li>
      <li><tt class="pipeline-fn">cst_process_comp()</tt>: a strategy label for situations 1 through 10. No total score is written.</li>
    </ul>
  </section>
</div>
