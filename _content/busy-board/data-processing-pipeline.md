<div class="pipeline-stages" role="list">
  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Read CSV</h4>
    <ul class="pipeline-stage-list">
      <li><tt>bb_read_csv</tt> — reads a raw Pavlovia CSV and returns a cleaned session table (exploration clicks, knowledge-test items, X-menu labels, and exit flags)</li>
    </ul>
  </section>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Extract information</h4>
    <ul class="pipeline-stage-list">
      <li><tt>extract_exploration</tt> — pulls the exploration click stream from a session</li>
      <li><tt>extract_knowledge</tt> — builds the 10-item knowledge-test table (one row per item)</li>
      <li><tt>bb_quit_flags</tt> — session-level play time, click counts, and how exploration / knowledge test ended</li>
      <li><tt>bb_keep_one_file</tt> — chooses one session per child when multiple files exist</li>
    </ul>
  </section>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Compute composite metrics</h4>
    <ul class="pipeline-stage-list">
      <li><tt>bb_flag_openMenu</tt> — flags menu UI and presses made while a menu is open</li>
      <li><tt>bb_board_clicks</tt> — keeps only board presses for exploration scoring</li>
      <li><tt>bb_metrics</tt> — collapses exploration clicks into composite task scores</li>
      <li><tt>bb_code_hssd_session</tt> — codes stay / switch / chase / new-object / return for one session</li>
    </ul>
  </section>
</div>
