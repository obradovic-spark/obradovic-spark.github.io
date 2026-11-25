<div class="var-group">
  <p class="var-group-heading">
    <span class="var-group-title">Exploration stream</span>
    <span class="var-group-blurb">Children's interaction with the busy board during free exploration</span>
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
        <td class="var-table-def">X-menu labels rewritten (<tt>quit_button_N</tt> → <tt>bb_x_open</tt>, <tt>yes_end_N</tt> → <tt>bb_x_yes</tt>, <tt>no_end_N</tt> → <tt>bb_x_no</tt>); asterisk stays as <tt>quit_button</tt> / <tt>quit_button_trial</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Finer part of the object</td>
        <td class="var-table-from"><tt>bb_ex_click_object_part</tt></td>
        <td class="var-table-def">Used as logged for press counting.</td>
      </tr>
      <tr>
        <td class="var-table-label">Time of the press</td>
        <td class="var-table-from"><tt>bb_ex_click_time</tt></td>
        <td class="var-table-def">Lightly rounded; clicks past the 6-minute rule can be cleared.</td>
      </tr>
      <tr>
        <td class="var-table-label">Order of presses</td>
        <td class="var-table-from"><tt>bb_ex_click_trial_num</tt></td>
        <td class="var-table-def">Renumbered to start at 1.</td>
      </tr>
      <tr>
        <td class="var-table-label">New input state after the press</td>
        <td class="var-table-from"><tt>bb_ex_click_input_new_state</tt></td>
        <td class="var-table-def">Blank / <tt>N/A</tt> cleaned to missing.</td>
      </tr>
      <tr>
        <td class="var-table-label">New output state after the press</td>
        <td class="var-table-from"><tt>bb_ex_click_output_new_state</tt></td>
        <td class="var-table-def">Blank / <tt>N/A</tt> cleaned to missing; later mapped to clean <tt>outcome</tt> labels in the click-level stream.</td>
      </tr>
      <tr>
        <td class="var-table-label">Time since previous press</td>
        <td class="var-table-from"><tt>bb_rt</tt></td>
        <td class="var-table-def">Computed from successive <tt>bb_ex_click_time</tt> values.</td>
      </tr>
      <tr>
        <td class="var-table-label">X-menu mouse list</td>
        <td class="var-table-from"><tt>bb_ex_mouse_clicks</tt></td>
        <td class="var-table-def">Copied from <tt>mouse*.clicked_name</tt> and relabeled like the X menu above.</td>
      </tr>
      <tr>
        <td class="var-table-label">Asterisk cancel menu taps</td>
        <td class="var-table-from"><tt>cancel_mouse.clicked_name</tt></td>
        <td class="var-table-def">Kept raw; used to confirm End game / End session.</td>
      </tr>
      <tr>
        <td class="var-table-label">Asterisk cancel screen start</td>
        <td class="var-table-from"><tt>cancel_screen.started</tt></td>
        <td class="var-table-def">Kept raw; used to detect knowledge-test asterisk.</td>
      </tr>
    </tbody>
  </table>
</div>

<div class="var-group">
  <p class="var-group-heading">
    <span class="var-group-title">Knowledge-test stream</span>
    <span class="var-group-blurb">Children's answers on the post-exploration knowledge questions</span>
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
        <td class="var-table-label">Item number (unified)</td>
        <td class="var-table-from"><tt>bb_kt_qnum</tt></td>
        <td class="var-table-def">Merged from <tt>bb_kt1_question_num</tt>, <tt>bb_kt2_question_num</tt>, and fixed item 10.</td>
      </tr>
      <tr>
        <td class="var-table-label">Question text (unified)</td>
        <td class="var-table-from"><tt>bb_kt_qtext</tt></td>
        <td class="var-table-def">Merged from <tt>bb_kt1_question_text</tt> / <tt>bb_kt2_question_text</tt>, then trimmed.</td>
      </tr>
      <tr>
        <td class="var-table-label">Response (unified)</td>
        <td class="var-table-from"><tt>bb_kt_response</tt></td>
        <td class="var-table-def">Merged from <tt>bb_kt1_click_object</tt>, <tt>bb_kt2_click_object</tt> / <tt>bb_k2t_click_object</tt>, and <tt>answer</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Item RT (unified)</td>
        <td class="var-table-from"><tt>bb_kt_rt</tt></td>
        <td class="var-table-def">Merged from <tt>bb_kt1_click_time</tt>, <tt>bb_kt2_click_time</tt>, and <tt>rt</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Item correctness</td>
        <td class="var-table-from"><tt>bb_kt_correct</tt></td>
        <td class="var-table-def">Scored against the answer key (<tt>1</tt> / <tt>0</tt> / <tt>NA</tt>).</td>
      </tr>
      <tr>
        <td class="var-table-label">Wide item scores</td>
        <td class="var-table-from"><tt>bb_kt_1</tt> … <tt>bb_kt_10</tt></td>
        <td class="var-table-def">Reshape of <tt>bb_kt_correct</tt>.</td>
      </tr>
    </tbody>
  </table>
</div>

<div class="var-group">
  <p class="var-group-heading">
    <span class="var-group-title">Session-level exit and duration</span>
    <span class="var-group-blurb">How long the child played and how each stage of the task ended</span>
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
        <td class="var-table-label">Play-time limit</td>
        <td class="var-table-from"><tt>bb_maxTime</tt></td>
        <td class="var-table-def">From <tt>bb_time_limit</tt> / <tt>Max.playtime</tt> / <tt>bb_ex_time_limit</tt>; minutes converted to seconds.</td>
      </tr>
      <tr>
        <td class="var-table-label">Total play time (seconds)</td>
        <td class="var-table-from"><tt>bb_totalPlayTime</tt></td>
        <td class="var-table-def">From <tt>bb_total_playtime</tt>; max explore click time, capped when needed.</td>
      </tr>
      <tr>
        <td class="var-table-label">Total play time (minutes)</td>
        <td class="var-table-from"><tt>bb_play_min</tt></td>
        <td class="var-table-def"><tt>bb_totalPlayTime</tt> / 60.</td>
      </tr>
      <tr>
        <td class="var-table-label">Board click count</td>
        <td class="var-table-from"><tt>bb_nClicks</tt></td>
        <td class="var-table-def">Counted from cleaned explore clicks (excluding X / thumbs-up / asterisk).</td>
      </tr>
      <tr>
        <td class="var-table-label">Questions answered</td>
        <td class="var-table-from"><tt>bb_nQuestions</tt></td>
        <td class="var-table-def">Counted from answered KT items.</td>
      </tr>
      <tr>
        <td class="var-table-label">How exploration ended</td>
        <td class="var-table-from"><tt>bb_exp_end_how</tt></td>
        <td class="var-table-def"><tt>x</tt>, <tt>asterisk</tt>, or <tt>timer</tt>; derived from confirmed X / asterisk / timer.</td>
      </tr>
      <tr>
        <td class="var-table-label">How the knowledge test ended</td>
        <td class="var-table-from"><tt>bb_kt_end_how</tt></td>
        <td class="var-table-def"><tt>asterisk</tt>, <tt>finished</tt>, or missing; missing if exploration ended on asterisk.</td>
      </tr>
      <tr>
        <td class="var-table-label">Whether X was opened in exploration</td>
        <td class="var-table-from"><tt>bb_exp_X</tt></td>
        <td class="var-table-def">Flag from X-menu events.</td>
      </tr>
      <tr>
        <td class="var-table-label">Whether asterisk was opened in exploration</td>
        <td class="var-table-from"><tt>bb_exp_asterisk</tt></td>
        <td class="var-table-def">Flag from asterisk events.</td>
      </tr>
      <tr>
        <td class="var-table-label">Whether asterisk was pressed during KT</td>
        <td class="var-table-from"><tt>bb_kt_asterisk</tt></td>
        <td class="var-table-def">Flag from cancel screen after KT start.</td>
      </tr>
      <tr>
        <td class="var-table-label">Count of X opens</td>
        <td class="var-table-from"><tt>bb_nX</tt></td>
        <td class="var-table-def">Counted from X-menu opens.</td>
      </tr>
      <tr>
        <td class="var-table-label">Count of asterisk presses</td>
        <td class="var-table-from"><tt>bb_nAsterisk</tt></td>
        <td class="var-table-def">Counted across exploration and KT.</td>
      </tr>
      <tr>
        <td class="var-table-label">Count of End game taps</td>
        <td class="var-table-from"><tt>bb_nEndGame</tt></td>
        <td class="var-table-def">Counted from the cancel menu.</td>
      </tr>
      <tr>
        <td class="var-table-label">Count of End session taps</td>
        <td class="var-table-from"><tt>bb_nEndSess</tt></td>
        <td class="var-table-def">Counted from the cancel menu.</td>
      </tr>
    </tbody>
  </table>
</div>

<div class="var-group">
  <p class="var-group-heading">
    <span class="var-group-title">Click-level coded stream</span>
    <span class="var-group-blurb">Board presses only, after menus are removed, coded for stay/switch behavior</span>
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
        <td class="var-table-label">Object as logged</td>
        <td class="var-table-from"><tt>object_9</tt></td>
        <td class="var-table-def">Taken from <tt>bb_ex_click_object</tt> (toggles/switches kept separate).</td>
      </tr>
      <tr>
        <td class="var-table-label">Object collapsed</td>
        <td class="var-table-from"><tt>object_7</tt></td>
        <td class="var-table-def"><tt>toggle1–3</tt> → <tt>toggle</tt>; <tt>switch1–3</tt> → <tt>switch</tt>; matching lights merged.</td>
      </tr>
      <tr>
        <td class="var-table-label">Input vs output</td>
        <td class="var-table-from"><tt>io_id</tt></td>
        <td class="var-table-def">From the form object map.</td>
      </tr>
      <tr>
        <td class="var-table-label">Raw output state text</td>
        <td class="var-table-from"><tt>output_state</tt></td>
        <td class="var-table-def">Carried from <tt>bb_ex_click_output_new_state</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Clean outcome after a press</td>
        <td class="var-table-from"><tt>outcome</tt></td>
        <td class="var-table-def">Raw state text mapped to short labels.</td>
      </tr>
      <tr>
        <td class="var-table-label">Stay on same object</td>
        <td class="var-table-from"><tt>stay</tt></td>
        <td class="var-table-def">Coded from adjacent presses.</td>
      </tr>
      <tr>
        <td class="var-table-label">Switch to a different object</td>
        <td class="var-table-from"><tt>switch</tt></td>
        <td class="var-table-def">Coded from adjacent presses.</td>
      </tr>
      <tr>
        <td class="var-table-label">Chase to linked output</td>
        <td class="var-table-from"><tt>chase</tt></td>
        <td class="var-table-def">Coded from adjacent presses.</td>
      </tr>
      <tr>
        <td class="var-table-label">Switch to a never-pressed object</td>
        <td class="var-table-from"><tt>new_object</tt></td>
        <td class="var-table-def">Coded from adjacent presses.</td>
      </tr>
      <tr>
        <td class="var-table-label">Return to a previously pressed object</td>
        <td class="var-table-from"><tt>return</tt></td>
        <td class="var-table-def">Coded from adjacent presses.</td>
      </tr>
    </tbody>
  </table>
</div>
