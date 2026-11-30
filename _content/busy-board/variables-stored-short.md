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
  <div class="var-group-note">
    <p>These responses are split across three groups of columns in the data file:</p>
    <ul>
      <li><span class="var-kt1">kt1</span> covers items 1-7. Children are asked to click the input that activates each distinctive output. Children can press anywhere on the board.</li>
      <li><span class="var-kt1">kt2</span> covers items 8 and 9. Children are asked to identify the probabilistic output that activates the least (item 8) and the most (item 9). Answer choices are limited to the three probabilistic inputs.</li>
      <li>Item 10 is logged separately (<tt>answer</tt>, <tt>rt</tt>). Children are asked to identify the output state predicted by the input state of the predictive contingency (the color of the input predicts the color of the output). Children are presented with 3 answer choices.</li>
    </ul>
  </div>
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
        <td class="var-table-from"><tt>bb_<span class="var-kt1">kt1</span>_question_num</tt> (items 1-7)<br><tt>bb_<span class="var-kt1">kt2</span>_question_num</tt> (items 8-9)</td>
        <td class="var-table-def">Question number</td>
      </tr>
      <tr>
        <td class="var-table-label">Response</td>
        <td class="var-table-from"><tt>bb_<span class="var-kt1">kt1</span>_click_object</tt> (items 1-7)<br><tt>bb_<span class="var-kt1">k2t</span>_click_object</tt> (items 8-9)<br><tt>answer</tt> (item 10)</td>
        <td class="var-table-def">Object clicked in each item.</td>
      </tr>
      <tr>
        <td class="var-table-label">Response time</td>
        <td class="var-table-from"><tt>bb_<span class="var-kt1">kt1</span>_click_time</tt> (items 1-7)<br><tt>bb_<span class="var-kt1">kt2</span>_click_time</tt> (items 8-9)<br><tt>rt</tt> (item 10)</td>
        <td class="var-table-def">Time in seconds since the item starts.</td>
      </tr>
    </tbody>
  </table>
</div>
