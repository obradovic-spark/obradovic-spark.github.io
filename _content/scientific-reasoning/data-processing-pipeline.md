<div class="pipeline-stages" role="list">
  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Read CSV</h4>
    <ul class="pipeline-stage-list">
      <li><tt>sr_read_csv</tt>: reads a raw Pavlovia CSV and returns the Garden task rows, with <!-- asterisk presses and --> exit flags</li>
    </ul>
  </section>

  <span class="pipeline-stage-arrow" aria-hidden="true">→</span>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Extract information</h4>
    <ul class="pipeline-stage-list">
      <li><tt>responses_afc</tt>: four-choice picture, screen place, and click time</li>
      <li><tt>responses_scene</tt>: the plant at the click, and the submit time</li>
      <li><tt>responses_multiselect</tt>: select-all objects still on, and the submit time</li>
      <li><tt>sr_keep_one_file</tt>: chooses one session per child when several files exist</li>
    </ul>
  </section>

  <span class="pipeline-stage-arrow" aria-hidden="true">→</span>

  <section class="pipeline-stage" role="listitem">
    <h4 class="pipeline-stage-title">Compute composite metrics</h4>
    <ul class="pipeline-stage-list">
      <li><tt>score_afc</tt>: 1 when the click is in the keyed place, 0 otherwise</li>
      <li><tt>score_scene</tt>: 1 when the plant at the click matches the keyed plant</li>
      <li><tt>score_multiselect</tt>: 1 only when every target is on and no distractor is on</li>
      <li><tt>sr_score_duration</tt>: time on the whole task and time on item screens, by block</li>
      <li><tt>sr_task_trajectory</tt>: one accuracy column per item, in screen order</li>
    </ul>
  </section>
</div>
