<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Questions and choices</span>
    <span class="var-group-blurb">The prompt, the two sides, and the side the child picked</span>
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
          <td class="var-table-label">Prompt</td>
          <td class="var-table-from"><tt>cp_trial_prompt_text</tt></td>
          <td class="var-table-def">Question text, in English or Spanish.</td>
        </tr>
        <tr>
          <td class="var-table-label">Left and right answers</td>
          <td class="var-table-from"><tt>cp_trial_left_text</tt>, <tt>cp_trial_right_text</tt></td>
          <td class="var-table-def">The two choices shown under the prompt.</td>
        </tr>
        <tr>
          <td class="var-table-label">Side picked</td>
          <td class="var-table-from"><tt>cp_trial_selected_side</tt></td>
          <td class="var-table-def">Left, right, or a replay of the audio.</td>
        </tr>
        <tr>
          <td class="var-table-label">Challenge choice</td>
          <td class="var-table-from"><tt>cp_trial_chose_challenge</tt></td>
          <td class="var-table-def">Task flag for whether the picked side was the challenge option.</td>
        </tr>
        <tr>
          <td class="var-table-label">Question timing</td>
          <td class="var-table-from"><tt>choice.started</tt>, <tt>choice.stopped</tt></td>
          <td class="var-table-def">Clock time when the question opened and when it closed.</td>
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
          <td class="var-table-from"><tt>cp_asterisk</tt>, <tt>cp_asterisk_rt</tt></td>
          <td class="var-table-def">An asterisk press and its time. The task has no <tt>current_task</tt> label, so processing starts at <tt>cp_instructions.started</tt>.</td>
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
