<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Object choices</span>
    <span class="var-group-blurb">The last press on each object, labeled in four ways</span>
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
        <td class="var-table-section" rowspan="5"><span class="var-table-section-label">Object choices</span></td>
        <td class="var-table-kind var-table-kind--recoded" rowspan="3">
          <div class="var-table-kind-stack" aria-label="Variables recoded">
            <span class="var-table-kind-label">Variables recoded</span>
          </div>
        </td>
        <td class="var-table-label">Vignette</td>
        <td class="var-table-from"><tt>as_vignette</tt></td>
        <td class="var-table-def">Read from the prompt: <tt>blocks</tt>, <tt>water</tt>, or <tt>key</tt>. English, Spanish, and Chinese wording are recognized.</td>
      </tr>
      <tr>
        <td class="var-table-label">Array</td>
        <td class="var-table-from"><tt>as_vignette_num</tt>, <tt>as_array_num</tt></td>
        <td class="var-table-def">The two numbers in <tt>as_question_num</tt>, split apart. The original column is dropped.</td>
      </tr>
      <tr>
        <td class="var-table-label">Selection</td>
        <td class="var-table-from"><tt>as_object_selected</tt></td>
        <td class="var-table-def">The last press on each object is kept. The array is then labeled <tt>Selected</tt>, <tt>Not Selected</tt>, <tt>All Selected</tt>, or <tt>None Selected</tt>. A blank press is treated as not selected, including when the child left before the array was finished.</td>
      </tr>
      <tr class="var-table-kind-start">
        <td class="var-table-kind var-table-kind--created" rowspan="2">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Vignette order</td>
        <td class="var-table-from"><tt>as_vignette_order</tt></td>
        <td class="var-table-def">The three vignette names in the order they appeared, separated by commas.</td>
      </tr>
      <tr>
        <td class="var-table-label">Wide responses</td>
        <td class="var-table-from"><tt>as_blocks_</tt>..., <tt>as_water_</tt>..., <tt>as_key_</tt>...</td>
        <td class="var-table-def">One column per object, named from the vignette, the array, the object number, and the object name. The v5 answer key is joined before this step. A vignette with fewer than 60 percent valid responses (<tt>Selected</tt> or <tt>Not Selected</tt>) is set to missing.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>
