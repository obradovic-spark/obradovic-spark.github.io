<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Picks and creations</span>
    <span class="var-group-blurb">The two pieces on a trial, and the object they made</span>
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
          <td class="var-table-def">On a mega-task file, rows kept for this task are labeled <tt>crafting</tt>.</td>
        </tr>
        <tr>
          <td class="var-table-label">Trial</td>
          <td class="var-table-from"><tt>cr_trial_num</tt></td>
          <td class="var-table-def">Trial number written by the task. Each trial holds two object picks.</td>
        </tr>
        <tr>
          <td class="var-table-label">Object picked</td>
          <td class="var-table-from"><tt>cr_object_selected</tt>, <tt>cr_object_rt</tt></td>
          <td class="var-table-def">The piece the child touched, including a <tt>type0</tt> or <tt>type1</tt> prefix, and the time of that touch.</td>
        </tr>
        <tr>
          <td class="var-table-label">Object made</td>
          <td class="var-table-from"><tt>cr_output_object</tt></td>
          <td class="var-table-def">The creation those two pieces produced. A repeat begins with <tt>invalid</tt>.</td>
        </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Exit</span>
    <span class="var-group-blurb">The X button and the asterisk menu</span>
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
          <td class="var-table-label">X button</td>
          <td class="var-table-from"><tt>cr_x_button</tt>, <tt>cr_x_button_rt</tt>, <tt>cr_x_yes</tt></td>
          <td class="var-table-def">An X press, its time, and the confirm.</td>
        </tr>
        <tr>
          <td class="var-table-label">Asterisk</td>
          <td class="var-table-from"><tt>cr_asterisk</tt>, <tt>cr_asterisk_rt</tt></td>
          <td class="var-table-def">An asterisk press and its time.</td>
        </tr>
        <tr>
          <td class="var-table-label">Confirm screen</td>
          <td class="var-table-from"><tt>asterisk_confirm</tt>, <tt>asterisk_confirm_rt</tt></td>
          <td class="var-table-def">The choice that closed the asterisk menu, and its time.</td>
        </tr>
      </tbody>
    </table>
  </div>
</details>
