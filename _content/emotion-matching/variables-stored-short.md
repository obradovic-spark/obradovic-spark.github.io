<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Pictures and the prompt</span>
    <span class="var-group-blurb">Four faces, the correct place, and the place the child touched</span>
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
          <td class="var-table-label">Child ID</td>
          <td class="var-table-from"><tt>participant</tt></td>
          <td class="var-table-def">Checked against the filename id during processing.</td>
        </tr>
        <tr>
          <td class="var-table-label">Four pictures</td>
          <td class="var-table-from"><tt>img_left</tt>, <tt>img_center_left</tt>, <tt>img_center_right</tt>, <tt>img_right</tt></td>
          <td class="var-table-def">The four pictures on the row, from left to right.</td>
        </tr>
        <tr>
          <td class="var-table-label">Correct picture and place</td>
          <td class="var-table-from"><tt>correct_choice</tt>, <tt>trial_correct_pos</tt></td>
          <td class="var-table-def">The keyed picture, and its place as a number from 1 to 4.</td>
        </tr>
        <tr>
          <td class="var-table-label">Prompts</td>
          <td class="var-table-from"><tt>p1_prompt_text</tt>, <tt>p2_prompt_text</tt>, <tt>text_prompt</tt></td>
          <td class="var-table-def">The first practice prompt, the follow-up practice prompt, and the test prompt.</td>
        </tr>
        <tr>
          <td class="var-table-label">Correct flags</td>
          <td class="var-table-from"><tt>p1_correct</tt>, <tt>p2_correct</tt>, <tt>trial_correct</tt></td>
          <td class="var-table-def">The task flag for the first practice response, the follow-up, and the test item.</td>
        </tr>
        <tr>
          <td class="var-table-label">Click and timing</td>
          <td class="var-table-from"><tt>p1_mouse.clicked_name</tt>, <tt>p2_mouse.clicked_name</tt>, <tt>emt_trial_mouse.clicked_name</tt></td>
          <td class="var-table-def">The clicked object on practice and test. Open and close times are <tt>p1_choice.started</tt>, <tt>p1_choice.stopped</tt>, and the same pair for <tt>p2_choice</tt> and <tt>emt_trial</tt>.</td>
        </tr>
      </tbody>
    </table>
  </div>
</details>

<!-- Asterisk exit paths: hold for now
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
          <td class="var-table-from"><tt>emt_asterisk</tt>, <tt>emt_asterisk_rt</tt></td>
          <td class="var-table-def">An asterisk press and its time. Columns are added as missing when an older file does not have them.</td>
        </tr>
        <tr>
          <td class="var-table-label">Confirm screen</td>
          <td class="var-table-from"><tt>cancel_mouse.clicked_name</tt>, <tt>cancel_mouse.time</tt></td>
          <td class="var-table-def">The choice on the cancel screen and its time.</td>
        </tr>
      </tbody>
    </table>
  </div>
</details>
-->
