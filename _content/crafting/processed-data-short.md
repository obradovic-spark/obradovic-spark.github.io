<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Picks</span>
    <span class="var-group-blurb">Object names cleaned, and the two picks on a trial numbered</span>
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
        <td class="var-table-section" rowspan="4"><span class="var-table-section-label">Picks</span></td>
        <td class="var-table-kind var-table-kind--recoded" rowspan="3">
          <div class="var-table-kind-stack" aria-label="Variables recoded">
            <span class="var-table-kind-label">Variables recoded</span>
          </div>
        </td>
        <td class="var-table-label">Object name</td>
        <td class="var-table-from"><tt>cr_object_selected</tt></td>
        <td class="var-table-def">The <tt>type0_</tt> or <tt>type1_</tt> prefix is removed.</td>
      </tr>
      <tr>
        <td class="var-table-label">Object kind</td>
        <td class="var-table-from"><tt>cr_object_type</tt></td>
        <td class="var-table-def"><tt>type0</tt> becomes <tt>basic</tt>. <tt>type1</tt> becomes <tt>extended</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Creation</td>
        <td class="var-table-from"><tt>cr_output_object</tt></td>
        <td class="var-table-def">A value that begins with <tt>invalid</tt> is rewritten as <tt>duplicate</tt>.</td>
      </tr>
      <tr class="var-table-kind-start">
        <td class="var-table-kind var-table-kind--created" rowspan="1">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Pick number</td>
        <td class="var-table-from"><tt>cr_trial_index</tt></td>
        <td class="var-table-def"><tt>1</tt> or <tt>2</tt> for the two picks inside one trial.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Session counts</span>
    <span class="var-group-blurb">Unique creations and repeats</span>
    <span class="io-map-hint io-map-hint--show">(Click here to display)</span>
    <span class="io-map-hint io-map-hint--hide">(Click to hide)</span>
  </summary>
  <div class="var-group-body">
    <p>These counts are defined in the processing script.</p>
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
        <td class="var-table-section" rowspan="2"><span class="var-table-section-label">Session counts</span></td>
        <td class="var-table-kind var-table-kind--created" rowspan="2">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Unique creations</td>
        <td class="var-table-from"><tt>cr_unique</tt>, <tt>cr_num_dup</tt></td>
        <td class="var-table-def">How many different objects were made, not counting duplicates, and how many duplicate creations there were.</td>
      </tr>
      <tr>
        <td class="var-table-label">First repeat</td>
        <td class="var-table-from"><tt>cr_first_dup</tt></td>
        <td class="var-table-def">Trial number of the first duplicate. Missing when the child never repeated a creation.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>
