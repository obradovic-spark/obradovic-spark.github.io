<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Attempts</span>
    <span class="var-group-blurb">Block, trial, and attempt letter pulled out of the task labels</span>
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
        <td class="var-table-section" rowspan="3"><span class="var-table-section-label">Attempts</span></td>
        <td class="var-table-kind var-table-kind--recoded" rowspan="3">
          <div class="var-table-kind-stack" aria-label="Variables recoded">
            <span class="var-table-kind-label">Variables recoded</span>
          </div>
        </td>
        <td class="var-table-label">Block and trial</td>
        <td class="var-table-from"><tt>cps_block</tt>, <tt>cps_trial</tt>, <tt>cps_attempt</tt></td>
        <td class="var-table-def">The <tt>BLOCK </tt> prefix is dropped. The trial number and the attempt letter (<tt>a</tt> or <tt>b</tt>) are split apart.</td>
      </tr>
      <tr>
        <td class="var-table-label">Buttons</td>
        <td class="var-table-from"><tt>cps_button</tt></td>
        <td class="var-table-def">The <tt>clickable_</tt> prefix is removed from the press names.</td>
      </tr>
      <tr>
        <td class="var-table-label">Efficient flag</td>
        <td class="var-table-from"><tt>cps_efficient_solution</tt></td>
        <td class="var-table-def">Kept as true or false.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Scores</span>
    <span class="var-group-blurb">Solved or not, and whether the path was the short one</span>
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
        <td class="var-table-section" rowspan="4"><span class="var-table-section-label">Scores</span></td>
        <td class="var-table-kind var-table-kind--created" rowspan="4">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Attempt id</td>
        <td class="var-table-from"><tt>trial_id</tt></td>
        <td class="var-table-def">Block, trial, and attempt joined with underscores. On test puzzles the <tt>_a</tt> ending is removed. A second attempt keeps <tt>_b</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Solved</td>
        <td class="var-table-from"><tt>solved</tt>, <tt>efficient</tt></td>
        <td class="var-table-def"><tt>solved</tt> is <tt>1</tt> when <tt>cps_egg_stuck</tt> is not true. <tt>efficient</tt> is that same <tt>1</tt> or <tt>0</tt> from the efficient flag.</td>
      </tr>
      <tr>
        <td class="var-table-label">Score</td>
        <td class="var-table-from"><tt>score</tt></td>
        <td class="var-table-def"><tt>Failed to Solve</tt>, <tt>Solved Inefficiently</tt>, or <tt>Solved Efficiently</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Time and wide scores</td>
        <td class="var-table-from"><tt>cps_rt</tt>, <tt>cps_score_</tt>..., <tt>cps_rt_</tt>...</td>
        <td class="var-table-def">Seconds from the trial stop minus the trial start. The session row then has one score column and one time column per attempt id.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>
