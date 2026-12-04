<div class="pipeline-stages" role="list">
  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Read CSV</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">sds_read_csv()</tt>: Reads a raw Pavlovia CSV and returns the Same-Different Selection rows for that file</li>
    </ul>
  </section>

  <span class="pipeline-stage-arrow" aria-hidden="true">→</span>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Extract information</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">sds_extract_kt()</tt>: Knowledge-test items, with the prompt, the card touched, and the attempt</li>
      <li><tt class="pipeline-fn">sds_extract_blocks()</tt>: One row per pair on practice and on the 3-card, 4-card, and 5-card blocks</li>
      <li><tt class="pipeline-fn">sds_quit_presses()</tt>: <!-- asterisk and --> Speaker presses, with the stage they occurred on</li>
      <li><tt class="pipeline-fn">sds_keep_one_file()</tt>: Chooses one session per child when several files exist</li>
    </ul>
  </section>

  <span class="pipeline-stage-arrow" aria-hidden="true">→</span>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Compute composite metrics</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">sds_kt_accuracy()</tt>: First-try accuracy and accuracy that counts a later correct try</li>
      <li><tt class="pipeline-fn">sds_score_practice()</tt>: Whether a practice pair shares a feature, and whether it repeats an earlier pair</li>
      <li><tt class="pipeline-fn">sds_perf_trial()</tt>: 1 when a trial's required matches were all accepted and none was a repeat</li>
      <li><tt class="pipeline-fn">sds_describe_session()</tt>: Last stage, block counts, and the flags for reaching the 5-card block</li>
      <li><tt class="pipeline-fn">sds_build_score_list()</tt>: One session row with the item scores, trial scores, and block means</li>
    </ul>
  </section>
</div>
