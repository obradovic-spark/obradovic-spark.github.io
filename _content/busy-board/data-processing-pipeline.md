<p class="pipeline-intro">We have prepared the following custom functions to facilitate processing of task data.</p>

<div class="pipeline-stages" role="list">
  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Read CSV</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">bb_read_csv()</tt> — reads a raw Pavlovia CSV and returns a cleaned session table (exploration clicks, knowledge-test items, X-menu labels, and exit flags)</li>
    </ul>
  </section>

  <span class="pipeline-stage-arrow" aria-hidden="true">→</span>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Extract information</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">extract_exploration()</tt> — pulls the exploration click stream from a session</li>
      <li><tt class="pipeline-fn">extract_knowledge()</tt> — builds the 10-item knowledge-test table (one row per item)</li>
      <li><tt class="pipeline-fn">bb_quit_flags()</tt> — session-level play time, click counts, and how exploration / knowledge test ended</li>
      <li><tt class="pipeline-fn">bb_keep_one_file()</tt> — chooses one session per child when multiple files exist</li>
    </ul>
  </section>

  <span class="pipeline-stage-arrow" aria-hidden="true">→</span>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Compute composite metrics</h4>
    <ul class="pipeline-stage-list">
      <li><tt class="pipeline-fn">bb_metrics()</tt> — collapses exploration clicks into composite task scores</li>
    </ul>
  </section>
</div>
