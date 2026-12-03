<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Select-all responses</span>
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
        <td class="var-table-section" rowspan="8"><span class="var-table-section-label">Select-all responses</span></td>
        <td class="var-table-kind var-table-kind--recoded" rowspan="1">
          <div class="var-table-kind-stack" aria-label="Variables recoded">
            <span class="var-table-kind-label">Variables recoded</span>
          </div>
        </td>
        <td class="var-table-label">Objects still selected</td>
        <td class="var-table-from"><tt>scir_selection</tt></td>
        <td class="var-table-def">A second click turns an object off, so an object is marked as selected only when it appears an odd number of times.</td>
      </tr>
      <tr class="var-table-kind-start">
        <td class="var-table-kind var-table-kind--created" rowspan="7">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Object still on</td>
        <td class="var-table-from"><tt>b1_q2_red_flower_1</tt></td>
        <td class="var-table-def">One <tt>1</tt>/<tt>0</tt> column for every object on that screen, targets and distractors. <tt>1</tt> means the object is still selected.</td>
      </tr>
      <tr>
        <td class="var-table-label">Submit time</td>
        <td class="var-table-from"><tt>b1_q2_rt</tt></td>
        <td class="var-table-def">Wide layout of the submit time for <tt>B1-Q2</tt>, <tt>B1-Q3</tt>, and <tt>B1-Q4</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Accuracy</td>
        <td class="var-table-from"><tt>sr_acc</tt><br><tt>b1_q2_acc</tt></td>
        <td class="var-table-def"><tt>1</tt> only when every target is on and no distractor is on. Missing a target, or leaving a distractor on, scores <tt>0</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Targets still selected</td>
        <td class="var-table-from"><tt>b1_q2_targets</tt></td>
        <td class="var-table-def">How many target objects are still on. The same suffix is written for <tt>B1-Q3</tt> and <tt>B1-Q4</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Distractors still selected</td>
        <td class="var-table-from"><tt>b1_q2_dist</tt></td>
        <td class="var-table-def">How many distractor objects are still on.</td>
      </tr>
      <tr>
        <td class="var-table-label">Presses on targets</td>
        <td class="var-table-from"><tt>b1_q2_clickTargets</tt></td>
        <td class="var-table-def">Presses that landed on a target, including presses that turned it off.</td>
      </tr>
      <tr>
        <td class="var-table-label">Presses on distractors</td>
        <td class="var-table-from"><tt>b1_q2_clickDist</tt></td>
        <td class="var-table-def">Presses that landed on a distractor, including presses that turned it off.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Scene-selection responses</span>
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
        <td class="var-table-section" rowspan="4"><span class="var-table-section-label">Scene-selection responses</span></td>
        <td class="var-table-kind var-table-kind--recoded" rowspan="1">
          <div class="var-table-kind-stack" aria-label="Variables recoded">
            <span class="var-table-kind-label">Variables recoded</span>
          </div>
        </td>
        <td class="var-table-label">Plant at the click</td>
        <td class="var-table-from"><tt>scir_selection_4</tt></td>
        <td class="var-table-def">Quotes removed. The plant is read from <tt>scir_mouse.x</tt> and <tt>scir_mouse.y</tt>, so a press on the submit arrow is not stored as a plant. On <tt>B4-Q2</tt> that arrow sits inside the sprinkler, and the logged name is replaced. <!-- An asterisk press is set to missing. --></td>
      </tr>
      <tr class="var-table-kind-start">
        <td class="var-table-kind var-table-kind--created" rowspan="3">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Plant chosen</td>
        <td class="var-table-from"><tt>b2_q2_choice</tt></td>
        <td class="var-table-def">One column per item. <tt>B2-Q2</tt> is <tt>b2_q2_choice</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Submit time</td>
        <td class="var-table-from"><tt>b2_q2_rt</tt></td>
        <td class="var-table-def">Wide layout of <tt>scir_submit_rt</tt>, or <tt>scir_trial_rt</tt> on older files.</td>
      </tr>
      <tr>
        <td class="var-table-label">Accuracy</td>
        <td class="var-table-from"><tt>sr_acc</tt><br><tt>b2_q2_acc</tt></td>
        <td class="var-table-def"><tt>1</tt> when the plant matches the keyed object, <tt>0</tt> when it does not.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Four-choice responses</span>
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
        <td class="var-table-section" rowspan="6"><span class="var-table-section-label">Four-choice responses</span></td>
        <td class="var-table-kind var-table-kind--recoded" rowspan="2">
          <div class="var-table-kind-stack" aria-label="Variables recoded">
            <span class="var-table-kind-label">Variables recoded</span>
          </div>
        </td>
        <td class="var-table-label">Picture file name</td>
        <td class="var-table-from"><tt>scir_afc4_response</tt></td>
        <td class="var-table-def">Folder path dropped. <tt>images/cropped_images/berries_4.png</tt> is kept as <tt>berries_4.png</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Screen place</td>
        <td class="var-table-from"><tt>scir_afc4_position</tt></td>
        <td class="var-table-def">Quotes and the doubled copy removed, and a trailing <tt>_image</tt> dropped. <!-- An asterisk press is set to missing and is not kept as an answer. --></td>
      </tr>
      <tr class="var-table-kind-start">
        <td class="var-table-kind var-table-kind--created" rowspan="4">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Picture chosen</td>
        <td class="var-table-from"><tt>b4_q3_choice</tt></td>
        <td class="var-table-def">One column per item, named from the item id. <tt>B4-Q3</tt> is <tt>b4_q3_choice</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Screen place</td>
        <td class="var-table-from"><tt>b4_q3_position</tt></td>
        <td class="var-table-def">Same wide layout for the cleaned place.</td>
      </tr>
      <tr>
        <td class="var-table-label">Response time</td>
        <td class="var-table-from"><tt>b4_q3_rt</tt></td>
        <td class="var-table-def">Same wide layout for <tt>scir_afc_rt</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Accuracy</td>
        <td class="var-table-from"><tt>sr_acc</tt><br><tt>b4_q3_acc</tt></td>
        <td class="var-table-def"><tt>1</tt> when the place matches the key for that item, <tt>0</tt> otherwise. The long table uses <tt>sr_acc</tt>. The wide table uses one <tt>_acc</tt> column per item.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Session exit, time, and scores</span>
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
        <td class="var-table-section" rowspan="10"><span class="var-table-section-label">Session exit, time, and scores</span></td>
        <td class="var-table-kind var-table-kind--created" rowspan="10">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Task version</td>
        <td class="var-table-from"><tt>sr_form</tt></td>
        <td class="var-table-def"><tt>full</tt> for the 22-item task, <tt>head_start</tt> for the 17-item task. Taken from the filename.</td>
      </tr>
      <tr>
        <td class="var-table-label">Left via the menu</td>
        <td class="var-table-from"><tt>sr_quit</tt></td>
        <td class="var-table-def"><tt>1</tt> when End game or End session was the button that closed the menu.</td>
      </tr>
      <tr>
        <td class="var-table-label">How the task ended</td>
        <td class="var-table-from"><tt>sr_quit_how</tt></td>
        <td class="var-table-def"><tt>end_game</tt>, <tt>end_session</tt>, or <tt>no_exit</tt>.</td>
      </tr>
      <!--
      <tr>
        <td class="var-table-label">Screen at exit</td>
        <td class="var-table-from"><tt>sr_exit_item</tt></td>
        <td class="var-table-def">Item id on the asterisk press that ended the task, such as <tt>B5-Q3</tt>, or <tt>intro</tt> when that press was on an instruction screen. Missing when the child did not exit this way. Cancel does not set it.</td>
      </tr>
      <tr>
        <td class="var-table-label">Asterisk presses</td>
        <td class="var-table-from"><tt>sr_nAsterisk</tt></td>
        <td class="var-table-def">Count of asterisk presses, including Cancel and a press with no menu choice.</td>
      </tr>
      -->
      <tr>
        <td class="var-table-label">End game taps</td>
        <td class="var-table-from"><tt>sr_nEndGame</tt></td>
        <td class="var-table-def">Count of End game taps, including taps that did not close the menu.</td>
      </tr>
      <tr>
        <td class="var-table-label">End session taps</td>
        <td class="var-table-from"><tt>sr_nEndSession</tt></td>
        <td class="var-table-def">Count of End session taps, including taps that did not close the menu.</td>
      </tr>
      <tr>
        <td class="var-table-label">Total time</td>
        <td class="var-table-from"><tt>total_time</tt></td>
        <td class="var-table-def">Seconds from the first timed start to the last timed end. Intro screens between items are included.</td>
      </tr>
      <tr>
        <td class="var-table-label">Time on item screens</td>
        <td class="var-table-from"><tt>total_rt</tt></td>
        <td class="var-table-def">Sum of time on item screens only. A later opening of the same item is timed on its own.</td>
      </tr>
      <tr>
        <td class="var-table-label">Time by block</td>
        <td class="var-table-from"><tt>b1_rt</tt> … <tt>b6_rt</tt></td>
        <td class="var-table-def">That same item-screen sum within each block. <tt>B3-Q5</tt> counts toward <tt>b3_rt</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Accuracy in screen order</td>
        <td class="var-table-from"><tt>B1-Q2</tt> …</td>
        <td class="var-table-def">One column per item, in the order the child saw them. Cells are <tt>0</tt>, <tt>1</tt>, or missing. The 22-item task and the 17-item Head Start task are stored as separate tables.</td>
      </tr>
      <tr>
        <td class="var-table-label">Response and accuracy</td>
        <td class="var-table-from"><tt>b1_q2_resp</tt><br><tt>b1_q2_acc</tt></td>
        <td class="var-table-def">One pair per item, in alphabetical order. The response is the picture, the plant, or the objects still selected.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>
