<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Exploration stream</span>
    <span class="var-group-blurb">Children's interaction with the busy board during free exploration</span>
    <span class="io-map-hint io-map-hint--show">(Click here to display)</span>
    <span class="io-map-hint io-map-hint--hide">(Click to hide)</span>
  </summary>
  <div class="var-group-body">
    <table class="var-table var-table--full">
      <thead>
        <tr>
          <th class="var-table-section" scope="col"><span class="sr-only">Section</span></th>
          <th class="var-table-kind" scope="col"><span class="sr-only">Kind</span></th>
          <th class="var-table-label" scope="col"></th>
          <th class="var-table-from" scope="col">Name in data file</th>
          <th class="var-table-def" scope="col">Description</th>
        </tr>
      </thead>
      <tbody>
      <tr class="var-table-section-start">
        <td class="var-table-section" rowspan="13"><span class="var-table-section-label">Exploration stream</span></td>
        <td class="var-table-kind var-table-kind--recoded" rowspan="5">
          <div class="var-table-kind-stack" aria-label="Variables recoded">
            <span class="var-table-kind-label">Variables recoded</span>
          </div>
        </td>
        <td class="var-table-label">Time of the press</td>
        <td class="var-table-from"><tt>bb_ex_click_time</tt></td>
        <td class="var-table-def">Lightly rounded. Clicks past the max-time rule can be cleared.</td>
      </tr>
      <tr>
        <td class="var-table-label">Order of presses</td>
        <td class="var-table-from"><tt>bb_ex_click_trial_num</tt></td>
        <td class="var-table-def">Renumbered to start at 1.</td>
      </tr>
      <tr>
        <td class="var-table-label">Board state after the press</td>
        <td class="var-table-from"><tt>bb_ex_click_<span class="var-io">input</span>_new_state</tt></td>
        <td class="var-table-def">Blank / <tt>N/A</tt> cleaned to missing for the <span class="var-io">input</span> state.</td>
      </tr>
      <tr>
        <td class="var-table-label">Board state after the press</td>
        <td class="var-table-from"><tt>bb_ex_click_<span class="var-io">output</span>_new_state</tt></td>
        <td class="var-table-def">Blank / <tt>N/A</tt> cleaned to missing for the <span class="var-io">output</span> state.</td>
      </tr>
      <!--
      <tr>
        <td class="var-table-label">X-menu mouse list</td>
        <td class="var-table-from"><tt>bb_ex_mouse_clicks</tt></td>
        <td class="var-table-def">Copied from <tt>mouse*.clicked_name</tt> and relabeled like the X menu above.</td>
      </tr>
      -->
      <!--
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
      -->
      <!--
      <tr>
        <td class="var-table-label">X menu open</td>
        <td class="var-table-from"><tt>quit_button_N</tt></td>
        <td class="var-table-def">Renamed to <tt>bb_x_open</tt> (e.g. <tt>quit_button_3</tt>, <tt>quit_button_34</tt>). Asterisk stays as <tt>quit_button</tt> / <tt>quit_button_trial</tt>.</td>
      </tr>
      -->
      <!--
      <tr>
        <td class="var-table-label">X menu confirm end</td>
        <td class="var-table-from"><tt>yes_end_N</tt></td>
        <td class="var-table-def">Renamed to <tt>bb_x_yes</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">X menu cancel end</td>
        <td class="var-table-from"><tt>no_end_N</tt></td>
        <td class="var-table-def">Renamed to <tt>bb_x_no</tt>.</td>
      </tr>
      -->
      <!--
      <tr>
        <td class="var-table-label">Play-time limit (seconds)</td>
        <td class="var-table-from"><tt>bb_time_limit</tt></td>
        <td class="var-table-def">From <tt>bb_ex_time_limit</tt> (mega) or <tt>Max.playtime</tt> (standalone); converted to seconds.</td>
      </tr>
      -->
      <!--
      <tr>
        <td class="var-table-label">Object as logged</td>
        <td class="var-table-from"><tt>object_9</tt></td>
        <td class="var-table-def">From <tt>bb_ex_click_object</tt>; toggles/switches kept separate.</td>
      </tr>
      <tr>
        <td class="var-table-label">Object collapsed</td>
        <td class="var-table-from"><tt>object_7</tt></td>
        <td class="var-table-def"><tt>toggle1–3</tt> → <tt>toggle</tt>; <tt>switch1–3</tt> → <tt>switch</tt>; matching lights merged.</td>
      </tr>
      -->
      <tr>
        <td class="var-table-label">Input vs output</td>
        <td class="var-table-from"><tt>io_id</tt></td>
        <td class="var-table-def">From the form object map: <tt>input</tt> or <tt>output</tt>.</td>
      </tr>
      <!--
      <tr>
        <td class="var-table-label">Raw output state text</td>
        <td class="var-table-from"><tt>output_state</tt></td>
        <td class="var-table-def">Carried from <tt>bb_ex_click_output_new_state</tt>.</td>
      </tr>
      -->
      <!--
      <tr>
        <td class="var-table-label">Press time</td>
        <td class="var-table-from"><tt>bb_ex_click_time</tt></td>
        <td class="var-table-def">Timing of the board press, carried from the exploration stream.</td>
      </tr>
      <tr>
        <td class="var-table-label">Time since previous press</td>
        <td class="var-table-from"><tt>bb_rt</tt></td>
        <td class="var-table-def">Seconds since previous board press; carried or recomputed.</td>
      </tr>
      -->
      <tr class="var-table-kind-start">
        <td class="var-table-kind var-table-kind--created" rowspan="8">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Clean outcome after a press</td>
        <td class="var-table-from"><tt>outcome</tt></td>
        <td class="var-table-def">Clean label from outcome map (e.g. <tt>juice_purple</tt>); <tt>Blank</tt> for null inputs.</td>
      </tr>
      <tr>
        <td class="var-table-label">Time since previous press</td>
        <td class="var-table-from"><tt>bb_rt</tt></td>
        <td class="var-table-def">Computed from successive <tt>bb_ex_click_time</tt> values.</td>
      </tr>
      <!--
      <tr>
        <td class="var-table-label">Ended via asterisk</td>
        <td class="var-table-from"><tt>bb_ended_asterisk_explore</tt></td>
        <td class="var-table-def"><tt>TRUE</tt> if exploration ended via asterisk + confirmed End game / End session.</td>
      </tr>
      <tr>
        <td class="var-table-label">Asterisk end section</td>
        <td class="var-table-from"><tt>bb_asterisk_ends_section</tt></td>
        <td class="var-table-def">Last cancel confirm after that asterisk: <tt>0</tt> = End game, <tt>1</tt> = End session.</td>
      </tr>
      -->
      <tr>
        <td class="var-table-label">X opens in exploration</td>
        <td class="var-table-from"><tt>bb_xbutton_exp</tt></td>
        <td class="var-table-def">Count of <tt>bb_x_open</tt> during exploration.</td>
      </tr>
      <!--
      <tr>
        <td class="var-table-label">Asterisk presses in exploration</td>
        <td class="var-table-from"><tt>bb_asterisk_exp</tt></td>
        <td class="var-table-def">Count of asterisk object presses, including cancelled opens.</td>
      </tr>
      -->
      <!--
      <tr>
        <td class="var-table-label">Ended via X</td>
        <td class="var-table-from"><tt>bb_ended_x_explore</tt></td>
        <td class="var-table-def"><tt>TRUE</tt> if exploration ended via X confirmation (<tt>bb_x_yes</tt>).</td>
      </tr>
      <tr>
        <td class="var-table-label">End game taps</td>
        <td class="var-table-from"><tt>bb_n_end_game</tt></td>
        <td class="var-table-def">Count of End game taps from <tt>cancel_mouse.clicked_name</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">End session taps</td>
        <td class="var-table-from"><tt>bb_n_end_session</tt></td>
        <td class="var-table-def">Count of End session taps from <tt>cancel_mouse.clicked_name</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Press index</td>
        <td class="var-table-from"><tt>step</tt></td>
        <td class="var-table-def">Press index within session after menu filter.</td>
      </tr>
      <tr>
        <td class="var-table-label">Session label</td>
        <td class="var-table-from"><tt>source_file</tt></td>
        <td class="var-table-def">From <tt>id</tt> + session time.</td>
      </tr>
      -->
      <tr>
        <td class="var-table-label">Stay on same object</td>
        <td class="var-table-from"><tt>stay</tt></td>
        <td class="var-table-def">1 if same object as previous press.</td>
      </tr>
      <tr>
        <td class="var-table-label">Switch to a different object</td>
        <td class="var-table-from"><tt>switch</tt></td>
        <td class="var-table-def">1 if different object from previous press.</td>
      </tr>
      <tr>
        <td class="var-table-label">Chase to linked output</td>
        <td class="var-table-from"><tt>chase</tt></td>
        <td class="var-table-def">1 if switch to the linked output of the previous input.</td>
      </tr>
      <tr>
        <td class="var-table-label">Switch to a never-pressed object</td>
        <td class="var-table-from"><tt>new_object</tt></td>
        <td class="var-table-def">1 if switch to an object not pressed earlier.</td>
      </tr>
      <tr>
        <td class="var-table-label">Return to a previously pressed object</td>
        <td class="var-table-from"><tt>return</tt></td>
        <td class="var-table-def">1 if switch back to an object pressed earlier (and not a chase).</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Knowledge-test stream</span>
    <span class="var-group-blurb">Children's answers on the post-exploration knowledge questions</span>
    <span class="io-map-hint io-map-hint--show">(Click here to display)</span>
    <span class="io-map-hint io-map-hint--hide">(Click to hide)</span>
  </summary>
  <div class="var-group-body">
    <table class="var-table var-table--full">
      <thead>
        <tr>
          <th class="var-table-section" scope="col"><span class="sr-only">Section</span></th>
          <th class="var-table-kind" scope="col"><span class="sr-only">Kind</span></th>
          <th class="var-table-label" scope="col"></th>
          <th class="var-table-from" scope="col">Name in data file</th>
          <th class="var-table-def" scope="col">Description</th>
        </tr>
      </thead>
      <tbody>
      <tr class="var-table-section-start">
        <td class="var-table-section" rowspan="8"><span class="var-table-section-label">Knowledge-test stream</span></td>
        <td class="var-table-kind var-table-kind--recoded" rowspan="4">
          <div class="var-table-kind-stack" aria-label="Variables recoded">
            <span class="var-table-kind-label">Variables recoded</span>
          </div>
        </td>
        <td class="var-table-label">Item number (unified)</td>
        <td class="var-table-from"><tt>bb_kt_qnum</tt></td>
        <td class="var-table-def">Merged from <tt>bb_kt1_question_num</tt>, <tt>bb_kt2_question_num</tt>, and fixed item 10.</td>
      </tr>
      <tr>
        <td class="var-table-label">Item text (unified)</td>
        <td class="var-table-from"><tt>bb_kt_qtext</tt></td>
        <td class="var-table-def">Merged from <tt>bb_kt1_question_text</tt> / <tt>bb_kt2_question_text</tt>, then trimmed.</td>
      </tr>
      <tr>
        <td class="var-table-label">Response recorded (unified)</td>
        <td class="var-table-from"><tt>bb_kt_response</tt></td>
        <td class="var-table-def">Merged from <tt>bb_kt1_click_object</tt>, <tt>bb_kt2_click_object</tt> / <tt>bb_k2t_click_object</tt>, and <tt>answer</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Response time (unified)</td>
        <td class="var-table-from"><tt>bb_kt_rt</tt></td>
        <td class="var-table-def">Merged from <tt>bb_kt1_click_time</tt>, <tt>bb_kt2_click_time</tt>, and <tt>rt</tt>.</td>
      </tr>
      <tr class="var-table-kind-start">
        <td class="var-table-kind var-table-kind--created" rowspan="4">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Item correct answer (key)</td>
        <td class="var-table-from"><tt>correct_answer</tt></td>
        <td class="var-table-def">Answer key for each item, according to the Busy board form (A or B).</td>
      </tr>
      <tr>
        <td class="var-table-label">Accuracy score</td>
        <td class="var-table-from"><tt>bb_kt_correct</tt></td>
        <td class="var-table-def">Response score against the answer key (<tt>1</tt> / <tt>0</tt> / <tt>NA</tt>).</td>
      </tr>
      <tr>
        <td class="var-table-label">Item-level accuracy</td>
        <td class="var-table-from"><tt>bb_kt_1</tt>, <tt>bb_kt_2</tt>, <tt>bb_kt_3</tt>, <tt>bb_kt_4</tt>, <tt>bb_kt_5</tt>, <tt>bb_kt_6</tt>, <tt>bb_kt_7</tt>, <tt>bb_kt_8</tt>, <tt>bb_kt_9</tt>, <tt>bb_kt_10</tt></td>
        <td class="var-table-def">Wide reshape of <tt>bb_kt_correct</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Questions answered</td>
        <td class="var-table-from"><tt>bb_n_questions</tt></td>
        <td class="var-table-def">Count of answered KT items.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Session-level exit and duration</span>
    <span class="var-group-blurb">How long the child played and how each stage of the task ended</span>
    <span class="io-map-hint io-map-hint--show">(Click here to display)</span>
    <span class="io-map-hint io-map-hint--hide">(Click to hide)</span>
  </summary>
  <div class="var-group-body">
    <table class="var-table var-table--full">
      <thead>
        <tr>
          <th class="var-table-section" scope="col"><span class="sr-only">Section</span></th>
          <th class="var-table-kind" scope="col"><span class="sr-only">Kind</span></th>
          <th class="var-table-label" scope="col"></th>
          <th class="var-table-from" scope="col">Name in data file</th>
          <th class="var-table-def" scope="col">Description</th>
        </tr>
      </thead>
      <tbody>
      <tr class="var-table-section-start">
        <td class="var-table-section" rowspan="12"><span class="var-table-section-label">Session-level exit and duration</span></td>
        <td class="var-table-kind var-table-kind--recoded" rowspan="3">
          <div class="var-table-kind-stack" aria-label="Variables recoded">
            <span class="var-table-kind-label">Variables recoded</span>
          </div>
        </td>
        <td class="var-table-label">Object pressed</td>
        <td class="var-table-from"><tt>bb_ex_click_object</tt></td>
        <td class="var-table-def">X-menu labels rewritten:
          <ul class="var-table-def-list">
            <li><tt>quit_button_N</tt> → <tt>bb_x_open</tt> (X button pressed; opens the cancel menu)</li>
            <li><tt>yes_end_N</tt> → <tt>bb_x_yes</tt> (confirms quit)</li>
            <li><tt>no_end_N</tt> → <tt>bb_x_no</tt> (cancels quit; goes back to the game)</li>
            <!-- <li>asterisk stays as <tt>quit_button</tt> / <tt>quit_button_trial</tt></li> -->
          </ul>
        </td>
      </tr>
      <tr>
        <td class="var-table-label">Play-time limit</td>
        <td class="var-table-from"><tt>bb_maxTime</tt></td>
        <td class="var-table-def">Play-time limit in seconds (from <tt>bb_time_limit</tt> / <tt>Max.playtime</tt> / <tt>bb_ex_time_limit</tt>).</td>
      </tr>
      <tr>
        <td class="var-table-label">Total play time (seconds)</td>
        <td class="var-table-from"><tt>bb_totalPlayTime</tt></td>
        <td class="var-table-def">Total exploration play time in seconds (from <tt>bb_total_playtime</tt>).</td>
      </tr>
      <tr class="var-table-kind-start">
        <td class="var-table-kind var-table-kind--created" rowspan="9">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Total play time (minutes)</td>
        <td class="var-table-from"><tt>bb_play_min</tt></td>
        <td class="var-table-def"><tt>bb_totalPlayTime</tt> / 60.</td>
      </tr>
      <tr>
        <td class="var-table-label">Board click count</td>
        <td class="var-table-from"><tt>bb_nClicks</tt></td>
        <td class="var-table-def">Counted from cleaned explore clicks (excluding X / thumbs-up <!-- / asterisk -->).</td>
      </tr>
      <tr>
        <td class="var-table-label">Questions answered</td>
        <td class="var-table-from"><tt>bb_nQuestions</tt></td>
        <td class="var-table-def">Counted from answered KT items.</td>
      </tr>
      <tr>
        <td class="var-table-label">How exploration ended</td>
        <td class="var-table-from"><tt>bb_exp_end_how</tt></td>
        <td class="var-table-def"><tt>x</tt><!-- , <tt>asterisk</tt> -->, or <tt>timer</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">How the knowledge test ended</td>
        <td class="var-table-from"><tt>bb_kt_end_how</tt></td>
        <td class="var-table-def"><!-- <tt>asterisk</tt>, --> <tt>finished</tt>, or missing.</td>
      </tr>
      <tr>
        <td class="var-table-label">Whether X was opened in exploration</td>
        <td class="var-table-from"><tt>bb_exp_X</tt></td>
        <td class="var-table-def">Flag from X-menu events.</td>
      </tr>
      <tr>
        <td class="var-table-label">Ended via X</td>
        <td class="var-table-from"><tt>bb_ended_x_explore</tt></td>
        <td class="var-table-def"><tt>TRUE</tt> if exploration ended via X confirmation (<tt>bb_x_yes</tt>).</td>
      </tr>
      <!--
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
        <td class="var-table-label">Asterisk opened during KT</td>
        <td class="var-table-from"><tt>bb_asterisk_kt</tt></td>
        <td class="var-table-def"><tt>TRUE</tt> if asterisk menu opened during KT.</td>
      </tr>
      <tr>
        <td class="var-table-label">KT ended via asterisk</td>
        <td class="var-table-from"><tt>bb_ended_asterisk_kt</tt></td>
        <td class="var-table-def"><tt>TRUE</tt> if KT ended via End game / End session.</td>
      </tr>
      -->
      <tr>
        <td class="var-table-label">Count of X opens</td>
        <td class="var-table-from"><tt>bb_nX</tt></td>
        <td class="var-table-def">Counted from X-menu opens.</td>
      </tr>
      <!--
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
      -->
      <tr>
        <td class="var-table-label">Played past limit</td>
        <td class="var-table-from"><tt>bb_play_past_limit</tt></td>
        <td class="var-table-def">Session flagged as past the 6-minute rule.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>
