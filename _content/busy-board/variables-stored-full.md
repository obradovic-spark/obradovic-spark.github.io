<table class="var-table var-table--full">
  <thead>
    <tr>
      <th class="var-table-section" scope="col"><span class="sr-only">Section</span></th>
      <th class="var-table-label" scope="col"></th>
      <th class="var-table-from" scope="col">Name in data file</th>
      <th class="var-table-def" scope="col">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr class="var-table-section-start">
      <td class="var-table-section" rowspan="5"><span class="var-table-section-label">Session identifiers</span></td>
      <td class="var-table-label">Working participant id</td>
      <td class="var-table-from">—</td>
      <td class="var-table-def">Filename prefix before <tt>_BusyBoard</tt> / <tt>_MAGIC*</tt> / <tt>_Kimochis*</tt> / <tt>_HeadStart1</tt>. Becomes the working participant id.</td>
    </tr>
    <tr>
      <td class="var-table-label">Session date/time</td>
      <td class="var-table-from">—</td>
      <td class="var-table-def">Filename date/time stamp (<tt>YYYY-MM-DD_HHhMM.SS</tt>). Parsed into a session timestamp.</td>
    </tr>
    <tr>
      <td class="var-table-label">Child ID</td>
      <td class="var-table-from"><tt>participant</tt></td>
      <td class="var-table-def">Checked against the filename id; mismatch is flagged.</td>
    </tr>
    <tr>
      <td class="var-table-label">Board form</td>
      <td class="var-table-from"><tt>bb_form</tt></td>
      <td class="var-table-def"><tt>"A"</tt> or <tt>"B"</tt> when present (newer mega-task files).</td>
    </tr>
    <tr>
      <td class="var-table-label">Current task label</td>
      <td class="var-table-from"><tt>current_task</tt></td>
      <td class="var-table-def">Mega-task only: used to locate Busy Board rows (<tt>busy_board</tt>, <tt>busy_board_form_a</tt>, <tt>busy_board_form_b</tt>); not kept as a final analysis column.</td>
    </tr>

    <tr class="var-table-section-start">
      <td class="var-table-section" rowspan="8"><span class="var-table-section-label">Exploration</span></td>
      <td class="var-table-label">Object pressed</td>
      <td class="var-table-from"><tt>bb_ex_click_object</tt></td>
      <td class="var-table-def">Object pressed on that explore row.</td>
    </tr>
    <tr>
      <td class="var-table-label">Time of the press</td>
      <td class="var-table-from"><tt>bb_ex_click_time</tt></td>
      <td class="var-table-def">Seconds from start of exploration.</td>
    </tr>
    <tr>
      <td class="var-table-label">Order of presses</td>
      <td class="var-table-from"><tt>bb_ex_click_trial_num</tt></td>
      <td class="var-table-def">Trial index (0-based in the CSV).</td>
    </tr>
    <tr>
      <td class="var-table-label">Finer part of the object</td>
      <td class="var-table-from"><tt>bb_ex_click_object_part</tt></td>
      <td class="var-table-def">Finer-grained part label (used for press counting).</td>
    </tr>
    <tr>
      <td class="var-table-label">New input state after the press</td>
      <td class="var-table-from"><tt>bb_ex_click_input_new_state</tt></td>
      <td class="var-table-def">New state of the input after the press.</td>
    </tr>
    <tr>
      <td class="var-table-label">New output state after the press</td>
      <td class="var-table-from"><tt>bb_ex_click_output_new_state</tt></td>
      <td class="var-table-def">New state of the linked output after the press.</td>
    </tr>
    <tr>
      <td class="var-table-label">Exploration mouse list</td>
      <td class="var-table-from"><tt>mouse*.clicked_name</tt></td>
      <td class="var-table-def">Exploration mouse list; holds X-menu taps on many mega-task files.</td>
    </tr>
    <!-- Asterisk exit paths: hold until sharing decision is clear
    <tr>
      <td class="var-table-label">Asterisk cancel menu taps</td>
      <td class="var-table-from"><tt>cancel_mouse.clicked_name</tt></td>
      <td class="var-table-def">Asterisk cancel menu taps (End game / End session / Cancel).</td>
    </tr>
    <tr>
      <td class="var-table-label">Asterisk cancel screen start</td>
      <td class="var-table-from"><tt>cancel_screen.started</tt></td>
      <td class="var-table-def">Cancel screen timing (used to detect knowledge-test asterisk).</td>
    </tr>
    -->
    <!-- Mega-task only: hold until sharing decision is clear
    <tr>
      <td class="var-table-label">Play-time limit (mega-task)</td>
      <td class="var-table-from"><tt>bb_ex_time_limit</tt></td>
      <td class="var-table-def">Mega-task play-time limit in minutes.</td>
    </tr>
    -->
    <tr>
      <td class="var-table-label">Play-time limit</td>
      <td class="var-table-from"><tt>Max.playtime</tt></td>
      <td class="var-table-def">Play-time limit in minutes (when present).</td>
    </tr>

    <tr class="var-table-section-start">
      <td class="var-table-section" rowspan="12"><span class="var-table-section-label">Knowledge test</span></td>
      <td class="var-table-label">KT1 item number</td>
      <td class="var-table-from"><tt>bb_kt1_question_num</tt></td>
      <td class="var-table-def">Question number in the first KT logging block (typically items 1–7).</td>
    </tr>
    <tr>
      <td class="var-table-label">KT1 item text</td>
      <td class="var-table-from"><tt>bb_kt1_question_text</tt></td>
      <td class="var-table-def">Question text in the first KT logging block.</td>
    </tr>
    <tr>
      <td class="var-table-label">KT1 response</td>
      <td class="var-table-from"><tt>bb_kt1_click_object</tt></td>
      <td class="var-table-def">Response in the first KT logging block.</td>
    </tr>
    <tr>
      <td class="var-table-label">KT1 response time</td>
      <td class="var-table-from"><tt>bb_kt1_click_time</tt></td>
      <td class="var-table-def">RT in the first KT logging block.</td>
    </tr>
    <tr>
      <td class="var-table-label">KT2 item number</td>
      <td class="var-table-from"><tt>bb_kt2_question_num</tt></td>
      <td class="var-table-def">Question number in the second KT logging block (typically later items).</td>
    </tr>
    <tr>
      <td class="var-table-label">KT2 item text</td>
      <td class="var-table-from"><tt>bb_kt2_question_text</tt></td>
      <td class="var-table-def">Question text in the second KT logging block.</td>
    </tr>
    <tr>
      <td class="var-table-label">KT2 response</td>
      <td class="var-table-from"><tt>bb_kt2_click_object</tt></td>
      <td class="var-table-def">Response in the second KT logging block.</td>
    </tr>
    <tr>
      <td class="var-table-label">KT2 response time</td>
      <td class="var-table-from"><tt>bb_kt2_click_time</tt></td>
      <td class="var-table-def">RT in the second KT logging block.</td>
    </tr>
    <tr>
      <td class="var-table-label">Item 10 response</td>
      <td class="var-table-from"><tt>answer</tt></td>
      <td class="var-table-def">Item 10 response when logged that way.</td>
    </tr>
    <tr>
      <td class="var-table-label">Item 10 response time</td>
      <td class="var-table-from"><tt>rt</tt></td>
      <td class="var-table-def">Item 10 RT when logged that way.</td>
    </tr>
    <tr>
      <td class="var-table-label">Knowledge-test start (v1)</td>
      <td class="var-table-from"><tt>knowledge_trial.started</tt></td>
      <td class="var-table-def">KT start time (Form variant; used to detect asterisk during KT).</td>
    </tr>
    <tr>
      <td class="var-table-label">Knowledge-test start (v2)</td>
      <td class="var-table-from"><tt>knowledge_trialv2.started</tt></td>
      <td class="var-table-def">KT start time (Form variant; used to detect asterisk during KT).</td>
    </tr>

    <tr class="var-table-section-start">
      <td class="var-table-section" rowspan="4"><span class="var-table-section-label">Exit &amp; duration inputs</span></td>
      <td class="var-table-label">Press time</td>
      <td class="var-table-from"><tt>bb_ex_click_time</tt></td>
      <td class="var-table-def">Used to compute observed play time.</td>
    </tr>
    <tr>
      <td class="var-table-label">Object pressed</td>
      <td class="var-table-from"><tt>bb_ex_click_object</tt></td>
      <td class="var-table-def">Used to detect exit objects (X / asterisk).</td>
    </tr>
    <!-- Mega-task only: hold until sharing decision is clear
    <tr>
      <td class="var-table-label">Play-time limit (mega-task)</td>
      <td class="var-table-from"><tt>bb_ex_time_limit</tt></td>
      <td class="var-table-def">Mega-task play-time limit (minutes).</td>
    </tr>
    -->
    <tr>
      <td class="var-table-label">Play-time limit</td>
      <td class="var-table-from"><tt>Max.playtime</tt></td>
      <td class="var-table-def">Play-time limit (minutes).</td>
    </tr>
    <!-- Mega-task / asterisk exit path: hold until sharing decision is clear
    <tr>
      <td class="var-table-label">Asterisk cancel menu taps</td>
      <td class="var-table-from"><tt>cancel_mouse.clicked_name</tt></td>
      <td class="var-table-def">End game / End session / Cancel taps.</td>
    </tr>
    -->
    <tr>
      <td class="var-table-label">KT response columns</td>
      <td class="var-table-from">—</td>
      <td class="var-table-def">Whether / how many items were answered.</td>
    </tr>
  </tbody>
</table>
