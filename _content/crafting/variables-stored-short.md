<div class="io-map-panel var-group var-group--static">
  <div class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Selections and creations</span>
  </div>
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
          <td class="var-table-label">Trial</td>
          <td class="var-table-from"><tt>cr_trial_num</tt></td>
          <td class="var-table-def">Trial number written by the task. Each trial holds two object selections.</td>
        </tr>
        <tr>
          <td class="var-table-label">Object selected</td>
          <td class="var-table-from"><tt>cr_object_selected</tt></td>
          <td class="var-table-def">The object touched by the child, including a <tt>type0</tt> or <tt>type1</tt> prefix identifying whether it was a basic or a secondary object, respectively.</td>
        </tr>
        <tr>
          <td class="var-table-label">Selection time</td>
          <td class="var-table-from"><tt>cr_object_rt</tt></td>
          <td class="var-table-def">The time of that touch.</td>
        </tr>
        <tr>
          <td class="var-table-label">Object made</td>
          <td class="var-table-from"><tt>cr_output_object</tt></td>
          <td class="var-table-def">The creation those two pieces produced. A repeat begins with <tt>invalid</tt>.</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

<div class="io-map-panel var-group var-group--static">
  <div class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Exit</span>
  </div>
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
          <td class="var-table-from"><tt>cr_x_button</tt></td>
          <td class="var-table-def">An press on the X button.</td>
        </tr>
        <tr>
          <td class="var-table-label">X button time</td>
          <td class="var-table-from"><tt>cr_x_button_rt</tt></td>
          <td class="var-table-def">The time of that X press.</td>
        </tr>
        <tr>
          <td class="var-table-label">X confirm</td>
          <td class="var-table-from"><tt>cr_x_yes</tt></td>
          <td class="var-table-def">Whether the child confirmed an exploration end after an X press.</td>
        </tr>
        <!--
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
        -->
      </tbody>
    </table>
  </div>
</div>
