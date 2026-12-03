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
        <td class="var-table-section" rowspan="8"><span class="var-table-section-label">Trial rows</span></td>
        <td class="var-table-kind var-table-kind--recoded" rowspan="6">
          <div class="var-table-kind-stack" aria-label="Variables recoded">
            <span class="var-table-kind-label">Variables recoded</span>
          </div>
        </td>
        <td class="var-table-label">Language</td>
        <td class="var-table-from"><tt>cst_language</tt></td>
        <td class="var-table-def">The language column, kept under this name.</td>
      </tr>
      <tr>
        <td class="var-table-label">Set</td>
        <td class="var-table-from"><tt>cst_set</tt></td>
        <td class="var-table-def">A becomes CST A. B becomes CST B. The value is copied onto the rows of that situation.</td>
      </tr>
      <tr>
        <td class="var-table-label">Situation number</td>
        <td class="var-table-from"><tt>cst_trial_num</tt></td>
        <td class="var-table-def">The number taken from <tt>cst_situation_label</tt>, then copied onto the response and replay rows <!-- , and asterisk rows -->. Question rows are dropped.</td>
      </tr>
      <tr>
        <td class="var-table-label">Question text</td>
        <td class="var-table-from"><tt>cst_question</tt></td>
        <td class="var-table-def"><tt>cst_prompt_text</tt>, copied onto those same rows.</td>
      </tr>
      <tr>
        <td class="var-table-label">Chosen place</td>
        <td class="var-table-from"><tt>cst_response_position</tt></td>
        <td class="var-table-def">The click name, rewritten from far left, middle left, middle right, and far right to left, center left, center right, and right.</td>
      </tr>
      <tr>
        <td class="var-table-label">Response time</td>
        <td class="var-table-from"><tt>cst_rt</tt></td>
        <td class="var-table-def">The answer-click time, <tt>cst_afc_mouse.time</tt>, rounded to three decimals. <!-- An asterisk row does not keep this time. --> Screen open and close stay in <tt>cst_time_start</tt> and <tt>cst_time_end</tt>.</td>
      </tr>
      <!--
      <tr>
        <td class="var-table-label">Asterisk</td>
        <td class="var-table-from"><tt>cst_asterisk</tt>, <tt>cst_asterisk_confirm</tt>, <tt>cst_asterisk_confirm_rt</tt></td>
        <td class="var-table-def">A press is stored as <tt>1</tt>. The confirm choice and its time are moved onto that press, except when the press happened during the intro.</td>
      </tr>
      -->
      <tr class="var-table-kind-start">
        <td class="var-table-kind var-table-kind--created" rowspan="2">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Row type</td>
        <td class="var-table-from"><tt>cst_type</tt></td>
        <td class="var-table-def"><tt>response</tt> or <tt>replay audio</tt><!-- , or <tt>asterisk</tt> -->. A click name that contains "audio" is the replay row. That label does not separate a speaker press from the automatic instruction replay.</td>
      </tr>
      <tr>
        <td class="var-table-label">Answer text</td>
        <td class="var-table-from"><tt>cst_response</tt></td>
        <td class="var-table-def">The wording from the scoring key, matched on the situation number and the chosen place. The answer image is dropped.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Session row</span>
    <span class="var-group-blurb">One column per situation, then a strategy on the first ten</span>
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
        <td class="var-table-section" rowspan="2"><span class="var-table-section-label">Session row</span></td>
        <td class="var-table-kind var-table-kind--created" rowspan="2">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Answers</td>
        <td class="var-table-from"><tt>cst_response_1</tt> through <tt>cst_response_10</tt>, <tt>act_response_1</tt>, <tt>act_response_2</tt></td>
        <td class="var-table-def">The answer text on each situation. Situations 11 and 12 are renamed to the two <tt>act_response</tt> columns. A missing situation stays missing. Only response rows are used.</td>
      </tr>
      <tr>
        <td class="var-table-label">Strategy</td>
        <td class="var-table-from"><tt>cst_strategy_1</tt> through <tt>cst_strategy_10</tt></td>
        <td class="var-table-def">One label for each of the first ten answers. Situations 11 and 12 are not labeled.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>
