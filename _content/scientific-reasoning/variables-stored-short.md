<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Session identifiers</span>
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
          <td class="var-table-label">Session date/time</td>
          <td class="var-table-from">—</td>
          <td class="var-table-def">Session timestamp parsed from the filename (<tt>YYYY-MM-DD_HHhMM.SS</tt>).</td>
        </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Select-all scene items</span>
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
          <td class="var-table-label">Item number</td>
          <td class="var-table-from"><tt>scir_item_num</tt></td>
          <td class="var-table-def">Item ID number.</td>
        </tr>
        <tr>
          <td class="var-table-label">Click list</td>
          <td class="var-table-from"><tt>scir_selection</tt></td>
          <td class="var-table-def">Every object clicked, including even clicks that would turn the selection off.</td>
        </tr>
        <tr>
          <td class="var-table-label">Screen type</td>
          <td class="var-table-from"><tt>scir_item_type</tt></td>
          <td class="var-table-def">Select-all items are labeled <tt>trial - scene selection</tt>.</td>
        </tr>
        <tr>
          <td class="var-table-label">Submit time</td>
          <td class="var-table-from"><tt>scir_submit_rt</tt></td>
          <td class="var-table-def">Time (in seconds) when the "Next" arrow is clicked to mark the end of the selection.</td>
        </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Scene-selection</span>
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
          <td class="var-table-label">Item number</td>
          <td class="var-table-from"><tt>scir_item_num</tt></td>
          <td class="var-table-def">Item ID number.</td>
        </tr>
        <tr>
          <td class="var-table-label">Logged object</td>
          <td class="var-table-from"><tt>scir_selection_4</tt></td>
          <td class="var-table-def">Name of the object selected.</td>
        </tr>
        <!--
        <tr>
          <td class="var-table-label">Click list</td>
          <td class="var-table-from"><tt>scir_selection</tt></td>
          <td class="var-table-def">Objects clicked on this item, in order.</td>
        </tr>        
        <tr>
          <td class="var-table-label">On or off</td>
          <td class="var-table-from"><tt>selection_active_or_deactive</tt></td>
          <td class="var-table-def">Whether each click in that list turned the object on or off.</td>
        </tr>        
        <tr>
          <td class="var-table-label">Click position</td>
          <td class="var-table-from"><tt>scir_mouse.x</tt><br><tt>scir_mouse.y</tt></td>
          <td class="var-table-def">Screen coordinates of the click. Used later to name the plant that was actually pressed.</td>
        </tr>
        -->
        <tr>
          <td class="var-table-label">Submit time</td>
          <td class="var-table-from"><tt>scir_submit_rt</tt></td>
          <td class="var-table-def">Seconds until a response is recorded.</td>
        </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Four-choice items</span>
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
          <td class="var-table-label">Item number</td>
          <td class="var-table-from"><tt>scir_item_num</tt></td>
          <td class="var-table-def">Item ID number.</td>
        </tr>
        <tr>
          <td class="var-table-label">Response clicked</td>
          <td class="var-table-from"><tt>scir_afc4_response</tt></td>
          <td class="var-table-def">Response the child clicked on, stored as an image path.</td>
        </tr>
        <tr>
          <td class="var-table-label">Response selected location</td>
          <td class="var-table-from"><tt>scir_afc4_position</tt></td>
          <td class="var-table-def">Location of the picture selected on screen: far-left, middle-left, middle-right, or far-right.</td>
        </tr>
        <tr>
          <td class="var-table-label">Response time</td>
          <td class="var-table-from"><tt>scir_afc_rt</tt></td>
          <td class="var-table-def">Time (in seconds) until a response is selected click.</td>
        </tr>
      </tbody>
    </table>
  </div>
</details>

<!-- Timing and the asterisk menu: hold for now
<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Timing and the asterisk menu</span>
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
          <td class="var-table-label">Screen start</td>
          <td class="var-table-from"><tt>scir_trial_start_time</tt></td>
          <td class="var-table-def">Clock time when the screen opened.</td>
        </tr>
        <tr>
          <td class="var-table-label">Screen end</td>
          <td class="var-table-from"><tt>scir_trial_end_time</tt></td>
          <td class="var-table-def">Clock time when the screen closed.</td>
        </tr>
        <tr>
          <td class="var-table-label">Mouse click name</td>
          <td class="var-table-from"><tt>*.clicked_name</tt></td>
          <td class="var-table-def">Asterisk presses, and the menu choice that followed: Cancel, End game, or End session.</td>
        </tr>
      </tbody>
    </table>
  </div>
</details>
-->
