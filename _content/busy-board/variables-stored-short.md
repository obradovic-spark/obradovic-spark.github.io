<div class="var-group">
  <p class="var-group-heading">
    <span class="var-group-title">Session identifiers</span>
    <span class="var-group-blurb">Participant ID and session date</span>
  </p>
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
      <tr>
        <td class="var-table-label">Board form</td>
        <td class="var-table-from"><tt>bb_form</tt></td>
        <td class="var-table-def"><tt>"A"</tt> or <tt>"B"</tt>.</td>
      </tr>
    </tbody>
  </table>
</div>

<div class="var-group">
  <p class="var-group-heading">
    <span class="var-group-title">Exploration stream</span>
    <span class="var-group-blurb">Each new press adds one row to this stream</span>
  </p>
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
        <td class="var-table-label">Object pressed</td>
        <td class="var-table-from"><tt>bb_ex_click_object</tt></td>
        <td class="var-table-def">Board object (input or output) pressed on that row.</td>
      </tr>
      <tr>
        <td class="var-table-label">Time of the press</td>
        <td class="var-table-from"><tt>bb_ex_click_time</tt></td>
        <td class="var-table-def">Seconds from the start of exploration.</td>
      </tr>
      <tr>
        <td class="var-table-label">Board state after the press</td>
        <td class="var-table-from"><tt>bb_ex_click_<span class="var-io">input</span>_new_state</tt><br><tt>bb_ex_click_<span class="var-io">output</span>_new_state</tt></td>
        <td class="var-table-def">State of the input pressed and the output associated with it after the press.</td>
      </tr>
      <tr>
        <td class="var-table-label">"X" button presses during exploration</td>
        <td class="var-table-from"><tt>mouse*.clicked_name</tt></td>
        <td class="var-table-def">Taps on the X button and its Quit menu (confirm or cancel ending exploration).</td>
      </tr>
      <tr>
        <td class="var-table-label">Play-time limit</td>
        <td class="var-table-from"><tt>Max.playtime</tt></td>
        <td class="var-table-def">Maximum amount of time the kid is allowed to explore (6 minutes by default).</td>
      </tr>
    </tbody>
  </table>
</div>

<div class="var-group">
  <p class="var-group-heading">
    <span class="var-group-title">Knowledge test (KT) responses</span>
    <span class="var-group-blurb">10 questions after exploration</span>
  </p>
  <p class="var-group-note"><span class="var-kt1">kt1</span> covers the first 7 items, where children click the input linked to each distinctive output. <span class="var-kt1">kt2</span> covers the last 3 items and tests contingency understanding: children identify which of the three probabilistic inputs has the lowest and highest chance of activating its output, and they are asked about the predictive stimuli, where the color of the input announces the next color of the output.</p>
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
        <td class="var-table-from"><tt>bb_<span class="var-kt1">kt1</span>_question_num</tt> (items 1-7)<br><tt>bb_<span class="var-kt1">kt2</span>_question_num</tt> (items 8-10)</td>
        <td class="var-table-def">Question number</td>
      </tr>
      <tr>
        <td class="var-table-label">Response</td>
        <td class="var-table-from"><tt>bb_<span class="var-kt1">kt1</span>_click_object</tt> (items 1-7)<br><tt>bb_<span class="var-kt1">kt2</span>_click_object</tt> (items 8-10)</td>
        <td class="var-table-def">Object clicked in response to each question.</td>
      </tr>
      <tr>
        <td class="var-table-label">Response time</td>
        <td class="var-table-from"><tt>bb_<span class="var-kt1">kt1</span>_click_time</tt> (items 1-7)<br><tt>bb_<span class="var-kt1">kt2</span>_click_time</tt> (items 8-10)</td>
        <td class="var-table-def">Time in seconds since the item starts.</td>
      </tr>
    </tbody>
  </table>
</div>
