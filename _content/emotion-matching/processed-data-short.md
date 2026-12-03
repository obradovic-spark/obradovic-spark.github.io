<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Trial rows</span>
    <span class="var-group-blurb">One row for an answer or a replay <!-- , or an asterisk press --></span>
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
        <td class="var-table-section" rowspan="9"><span class="var-table-section-label">Trial rows</span></td>
        <td class="var-table-kind var-table-kind--recoded" rowspan="2">
          <div class="var-table-kind-stack" aria-label="Variables recoded">
            <span class="var-table-kind-label">Variables recoded</span>
          </div>
        </td>
        <td class="var-table-label">Picture names</td>
        <td class="var-table-from"><tt>emt_img1</tt> through <tt>emt_img4</tt>, <tt>emt_img_correct</tt></td>
        <td class="var-table-def">The four picture columns and the correct picture, with the folder path and the <tt>.jpg</tt> ending removed.</td>
      </tr>
      <tr>
        <td class="var-table-label">Correct place</td>
        <td class="var-table-from"><tt>emt_position_correct</tt></td>
        <td class="var-table-def"><tt>trial_correct_pos</tt> rewritten from 1 through 4 to left, center left, center right, and right. Practice rows do not have this value.</td>
      </tr>
      <!--
      <tr>
        <td class="var-table-label">Asterisk</td>
        <td class="var-table-from"><tt>emt_asterisk</tt>, <tt>emt_asterisk_confirm</tt>, <tt>emt_asterisk_confirm_rt</tt></td>
        <td class="var-table-def">A press is stored as <tt>1</tt>. The confirm choice and its time are moved onto that press. On an asterisk row, the correct flag, the correct place, and the response time are cleared.</td>
      </tr>
      -->
      <tr class="var-table-kind-start">
        <td class="var-table-kind var-table-kind--created" rowspan="7">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Question text</td>
        <td class="var-table-from"><tt>emt_question</tt></td>
        <td class="var-table-def">Built from <tt>p1_prompt_text</tt> and <tt>text_prompt</tt>. Line breaks and extra spaces are removed. The intro line about faces is set to missing. Rows whose text contains "hear" are dropped. The follow-up prompt is not kept.</td>
      </tr>
      <tr>
        <td class="var-table-label">Chosen place</td>
        <td class="var-table-from"><tt>emt_response_position</tt></td>
        <td class="var-table-def">Read from the click name (<tt>box1</tt> through <tt>box4</tt>) and labeled left, center left, center right, or right.</td>
      </tr>
      <tr>
        <td class="var-table-label">Trial number</td>
        <td class="var-table-from"><tt>emt_trial_num</tt></td>
        <td class="var-table-def">Counted from rows that have a correct picture. The last question on a trial is the one that is kept.</td>
      </tr>
      <tr>
        <td class="var-table-label">Practice number</td>
        <td class="var-table-from"><tt>emt_practice</tt></td>
        <td class="var-table-def"><tt>1</tt> is the first practice response. <tt>2</tt> is the follow-up. Test rows stay missing.</td>
      </tr>
      <tr>
        <td class="var-table-label">Correct flag</td>
        <td class="var-table-from"><tt>emt_correct</tt></td>
        <td class="var-table-def">The task flags <tt>p1_correct</tt>, <tt>p2_correct</tt>, and <tt>trial_correct</tt>, collapsed into one column. A text value of FALSE on the follow-up is stored as <tt>0</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Response time</td>
        <td class="var-table-from"><tt>emt_rt</tt></td>
        <td class="var-table-def">Seconds from <tt>emt_time_end</tt> minus <tt>emt_time_start</tt>, rounded to three decimals. Those two clocks are the practice and test open and close times, collapsed into one pair.</td>
      </tr>
      <tr>
        <td class="var-table-label">Audio replay</td>
        <td class="var-table-from"><tt>emt_replay_audio</tt></td>
        <td class="var-table-def"><tt>1</tt> when the click name contains "speaker". Other rows stay missing.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Session score</span>
    <span class="var-group-blurb">Practice scores, twelve test scores, and a mean</span>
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
        <td class="var-table-section" rowspan="3"><span class="var-table-section-label">Session score</span></td>
        <td class="var-table-kind var-table-kind--created" rowspan="3">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Practice scores</td>
        <td class="var-table-from"><tt>emt_correct_p1</tt>, <tt>emt_correct_p2</tt></td>
        <td class="var-table-def">The correct flag on practice 1 and practice 2. A score is written only when that practice number appears on exactly one row. Otherwise it stays missing.</td>
      </tr>
      <tr>
        <td class="var-table-label">Test scores</td>
        <td class="var-table-from"><tt>emt_correct_t1</tt> through <tt>emt_correct_t12</tt></td>
        <td class="var-table-def">The correct flag on test rows, which are rows with no practice number and a correct flag. A missing item stays missing.</td>
      </tr>
      <tr>
        <td class="var-table-label">Accuracy</td>
        <td class="var-table-from"><tt>emt_acc</tt></td>
        <td class="var-table-def">Mean of the twelve test flags, rounded to three decimals. Written only when all twelve are present. Practice is not included.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>
