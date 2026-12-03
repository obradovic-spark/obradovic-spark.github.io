<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Question rows</span>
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
        <td class="var-table-section" rowspan="6"><span class="var-table-section-label">Question rows</span></td>
        <td class="var-table-kind var-table-kind--recoded" rowspan="3">
          <div class="var-table-kind-stack" aria-label="Variables recoded">
            <span class="var-table-kind-label">Variables recoded</span>
          </div>
        </td>
        <td class="var-table-label">Question text</td>
        <td class="var-table-from"><tt>cp_question</tt></td>
        <td class="var-table-def">Trailing spaces removed, and the ellipsis and apostrophe characters made consistent.</td>
      </tr>
      <tr>
        <td class="var-table-label">Side picked</td>
        <td class="var-table-from"><tt>cp_response_side</tt></td>
        <td class="var-table-def">A replay press is cleared off this column. Left and right stay.</td>
      </tr>
      <tr>
        <td class="var-table-label">Challenge flag</td>
        <td class="var-table-from"><tt>cp_score</tt></td>
        <td class="var-table-def">The task flag <tt>cp_trial_chose_challenge</tt>, kept under this name.</td>
      </tr>
      <tr class="var-table-kind-start">
        <td class="var-table-kind var-table-kind--created" rowspan="3">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Question number</td>
        <td class="var-table-from"><tt>cp_trial_num</tt>, <tt>cp_practice</tt></td>
        <td class="var-table-def">Read from the question text. <tt>0</tt> is practice. <tt>1</tt> through <tt>6</tt> are the test questions. <tt>cp_practice</tt> is <tt>1</tt> on the practice row.</td>
      </tr>
      <tr>
        <td class="var-table-label">Row type</td>
        <td class="var-table-from"><tt>cp_data_type</tt></td>
        <td class="var-table-def"><tt>response</tt> or <tt>replay audio</tt><!-- , or <tt>asterisk</tt> -->.</td>
      </tr>
      <tr>
        <td class="var-table-label">Response time</td>
        <td class="var-table-from"><tt>cp_rt</tt></td>
        <td class="var-table-def">Seconds from <tt>cp_time_end</tt> minus <tt>cp_time_start</tt>. Missing when the row is not an answer or a replay.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Session score</span>
    <span class="var-group-blurb">One column per test question, then a mean</span>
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
        <td class="var-table-section" rowspan="2"><span class="var-table-section-label">Session score</span></td>
        <td class="var-table-kind var-table-kind--created" rowspan="2">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Item scores</td>
        <td class="var-table-from"><tt>cp_1</tt> through <tt>cp_6</tt></td>
        <td class="var-table-def">The challenge flag on each test question. Practice (<tt>cp_0</tt>) is dropped. A missing question stays missing.</td>
      </tr>
      <tr>
        <td class="var-table-label">Mean</td>
        <td class="var-table-from"><tt>cp</tt></td>
        <td class="var-table-def">Mean of the six test flags, written only when all six are present.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>
