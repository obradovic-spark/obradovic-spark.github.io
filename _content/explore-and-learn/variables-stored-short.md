<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Topics, facts, and choices</span>
    <span class="var-group-blurb">What the child opened, and what they asked for next</span>
    <span class="io-map-hint io-map-hint--show">(Click here to display)</span>
    <span class="io-map-hint io-map-hint--hide">(Click to hide)</span>
  </summary>
  <div class="var-group-body">
    <table class="var-table">
      <thead>
        <tr>
          <th class="var-table-label"></th>
          <th class="var-table-from">Name in data file</th>
          <th class="var-table-def">Description</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td class="var-table-label">Task label</td>
          <td class="var-table-from"><tt>current_task</tt></td>
          <td class="var-table-def">Rows kept for this task contain <tt>explore_and_learn</tt>.</td>
        </tr>
        <tr>
          <td class="var-table-label">Language</td>
          <td class="var-table-from"><tt>language</tt></td>
          <td class="var-table-def">Language stored on the file. Missing when the column is absent.</td>
        </tr>
        <tr>
          <td class="var-table-label">Topic</td>
          <td class="var-table-from"><tt>el_topic_choice</tt></td>
          <td class="var-table-def">Topic the child opened, with start and stop times in <tt>el_topic_choice_start</tt> and <tt>el_topic_choice_stop</tt>.</td>
        </tr>
        <tr>
          <td class="var-table-label">Subtopic</td>
          <td class="var-table-from"><tt>el_subtopic_choice</tt></td>
          <td class="var-table-def">Subtopic inside that topic, with its own start and stop times.</td>
        </tr>
        <tr>
          <td class="var-table-label">Fact</td>
          <td class="var-table-from"><tt>el_fact_text</tt></td>
          <td class="var-table-def">Fact that played, with <tt>el_fact_start</tt> and <tt>el_fact_stop</tt>.</td>
        </tr>
        <tr>
          <td class="var-table-label">Next choice</td>
          <td class="var-table-from"><tt>el_choice</tt></td>
          <td class="var-table-def"><tt>new_topic</tt>, <tt>tell_me_more</tt>, or <tt>rpt_fact</tt>, with <tt>el_choice_start</tt> and <tt>el_choice_stop</tt>.</td>
        </tr>
        <tr>
          <td class="var-table-label">End exploring</td>
          <td class="var-table-from"><tt>end_explore_pressed</tt></td>
          <td class="var-table-def">Press that closed exploration.</td>
        </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Exit</span>
    <span class="var-group-blurb">Asterisk presses and the confirm screen</span>
    <span class="io-map-hint io-map-hint--show">(Click here to display)</span>
    <span class="io-map-hint io-map-hint--hide">(Click to hide)</span>
  </summary>
  <div class="var-group-body">
    <table class="var-table">
      <thead>
        <tr>
          <th class="var-table-label"></th>
          <th class="var-table-from">Name in data file</th>
          <th class="var-table-def">Description</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td class="var-table-label">Asterisk</td>
          <td class="var-table-from"><tt>el_asterisk</tt>, <tt>el_asterisk_rt</tt></td>
          <td class="var-table-def">An asterisk press and its time.</td>
        </tr>
        <tr>
          <td class="var-table-label">Confirm screen</td>
          <td class="var-table-from"><tt>cancel_mouse.clicked_name</tt>, <tt>cancel_mouse.time</tt></td>
          <td class="var-table-def">The choice on the cancel screen and its time. Duplicate <tt>asterisk_confirm</tt> columns are not used.</td>
        </tr>
      </tbody>
    </table>
  </div>
</details>
