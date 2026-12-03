<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Trials and taps</span>
    <span class="var-group-blurb">The sequence, each square, and whether it matched</span>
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
        <td class="var-table-section" rowspan="6"><span class="var-table-section-label">Trials and taps</span></td>
        <td class="var-table-kind var-table-kind--recoded" rowspan="2">
          <div class="var-table-kind-stack" aria-label="Variables recoded">
            <span class="var-table-kind-label">Variables recoded</span>
          </div>
        </td>
        <td class="var-table-label">Square name</td>
        <td class="var-table-from"><tt>wm_response</tt></td>
        <td class="var-table-def">The word <tt>square</tt> is stripped from the press name. A quit press is <!-- moved onto the asterisk column and --> cleared here.</td>
      </tr>
      <tr>
        <td class="var-table-label">Block</td>
        <td class="var-table-from"><tt>wm_block</tt></td>
        <td class="var-table-def">Blank cells are filled from the surrounding rows and kept in order: <tt>forward</tt>, then <tt>backward</tt>.</td>
      </tr>
      <tr class="var-table-kind-start">
        <td class="var-table-kind var-table-kind--created" rowspan="4">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Row type</td>
        <td class="var-table-from"><tt>wm_data_type</tt></td>
        <td class="var-table-def"><tt>trial</tt>, <tt>response</tt>, <!-- <tt>asterisk</tt>, <tt>asterisk confirm</tt>, --> <tt>quit</tt>, or <tt>exclude response</tt> for a tap that came before the quit menu opened.</td>
      </tr>
      <tr>
        <td class="var-table-label">Trial number</td>
        <td class="var-table-from"><tt>wm_trial_num</tt>, <tt>wm_trial_incomplete</tt></td>
        <td class="var-table-def">Trials are numbered within the file. <tt>wm_trial_incomplete</tt> is <tt>1</tt> on a trial that did not finish.</td>
      </tr>
      <tr>
        <td class="var-table-label">Tap target</td>
        <td class="var-table-from"><tt>wm_response_num</tt>, <tt>wm_response_target</tt></td>
        <td class="var-table-def">The tap's place in the sequence, and the square that place was supposed to be.</td>
      </tr>
      <tr>
        <td class="var-table-label">Correct</td>
        <td class="var-table-from"><tt>wm_trial_correct</tt>, <tt>wm_response_correct</tt></td>
        <td class="var-table-def"><tt>1</tt> when the trial sequence matches the target, and <tt>1</tt> when a single tap matches its place in that target.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Session scores</span>
    <span class="var-group-blurb">Practice and test totals for each block</span>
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
        <td class="var-table-section" rowspan="2"><span class="var-table-section-label">Session scores</span></td>
        <td class="var-table-kind var-table-kind--created" rowspan="2">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Practice</td>
        <td class="var-table-from"><tt>wm_fp_num</tt>, <tt>wm_fp_correct</tt>, <tt>wm_bp_num</tt>, <tt>wm_bp_correct</tt></td>
        <td class="var-table-def">How many practice trials ran in the forward and backward blocks, and whether any of them was correct.</td>
      </tr>
      <tr>
        <td class="var-table-label">Test totals</td>
        <td class="var-table-from"><tt>wm_ft_correct</tt>, <tt>wm_bt_correct</tt></td>
        <td class="var-table-def">Number of correct forward test trials, and number of correct backward test trials.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>
