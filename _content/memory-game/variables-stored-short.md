<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Sequences and taps</span>
    <span class="var-group-blurb">The target sequence, the squares touched, and which block this was</span>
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
          <td class="var-table-def">Rows kept for this task are labeled <tt>memory_game</tt>.</td>
        </tr>
        <tr>
          <td class="var-table-label">Block</td>
          <td class="var-table-from"><tt>wm_block</tt></td>
          <td class="var-table-def"><tt>forward</tt> or <tt>backward</tt>. The backward block is not in every file.</td>
        </tr>
        <tr>
          <td class="var-table-label">Practice flags</td>
          <td class="var-table-from"><tt>prac_trials.ran</tt>, <tt>prac_trials_backward.ran</tt></td>
          <td class="var-table-def">Whether the row belongs to the forward or backward practice.</td>
        </tr>
        <tr>
          <td class="var-table-label">Target sequence</td>
          <td class="var-table-from"><tt>wm_trial_target</tt></td>
          <td class="var-table-def">The sequence the child was asked to repeat.</td>
        </tr>
        <tr>
          <td class="var-table-label">Trial response</td>
          <td class="var-table-from"><tt>wm_trial_response</tt>, <tt>wm_trial_rt</tt></td>
          <td class="var-table-def">The sequence recorded for the trial, and the trial time.</td>
        </tr>
        <tr>
          <td class="var-table-label">Square tapped</td>
          <td class="var-table-from"><tt>mouse.clicked_name</tt>, <tt>mouse.time</tt></td>
          <td class="var-table-def">Each square press and its time.</td>
        </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Exit</span>
    <span class="var-group-blurb">Quit presses and the confirm screen</span>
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
          <td class="var-table-label">Quit</td>
          <td class="var-table-from"><tt>wm_asterisk</tt>, <tt>quit_mouse*.clicked_name</tt></td>
          <td class="var-table-def">Asterisk and quit-button presses. Their times are collapsed into one column.</td>
        </tr>
        <tr>
          <td class="var-table-label">Confirm screen</td>
          <td class="var-table-from"><tt>cancel_mouse.clicked_name</tt>, <tt>cancel_mouse.time</tt></td>
          <td class="var-table-def">The choice that closed the quit menu, and its time.</td>
        </tr>
      </tbody>
    </table>
  </div>
</details>
