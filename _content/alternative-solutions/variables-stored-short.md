<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Objects</span>
    <span class="var-group-blurb">The prompt, the object, and whether it was selected</span>
    <span class="io-map-hint io-map-hint--show">(Click here to display)</span>
    <span class="io-map-hint io-map-hint--hide">(Click to hide)</span>
  </summary>
  <div class="var-group-body">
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
          <td class="var-table-label">Task label</td>
          <td class="var-table-from"><tt>current_task</tt></td>
          <td class="var-table-def">Rows kept for this task are labeled <tt>alternative_solutions_noverbal</tt>.</td>
        </tr>
        <tr>
          <td class="var-table-label">Language</td>
          <td class="var-table-from"><tt>language</tt></td>
          <td class="var-table-def">Language stored on the file. Vignette names are also read from English, Spanish, and Chinese prompt text.</td>
        </tr>
        <tr>
          <td class="var-table-label">Prompt</td>
          <td class="var-table-from"><tt>as_item_text</tt></td>
          <td class="var-table-def">The sentence that identifies the vignette. It is not kept after the vignette name is assigned.</td>
        </tr>
        <tr>
          <td class="var-table-label">Question</td>
          <td class="var-table-from"><tt>as_question_num</tt></td>
          <td class="var-table-def">Two numbers joined by an underscore: the vignette and the array.</td>
        </tr>
        <tr>
          <td class="var-table-label">Object</td>
          <td class="var-table-from"><tt>as_object</tt>, <tt>as_object_selected</tt>, <tt>as_object_rt</tt></td>
          <td class="var-table-def">The object, whether it was on, and the time of the press. Each array has six objects.</td>
        </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Exit</span>
    <span class="var-group-blurb">Asterisk presses and the confirm screen</span>
    <span class="io-map-hint io-map-hint--show">(Click here to display)</span>
    <span class="io-map-hint io-map-hint--hide">(Click to hide)</span>
  </summary>
  <div class="var-group-body">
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
          <td class="var-table-label">Asterisk</td>
          <td class="var-table-from"><tt>as_asterisk</tt>, <tt>as_asterisk_rt</tt></td>
          <td class="var-table-def">An asterisk press and its time.</td>
        </tr>
        <tr>
          <td class="var-table-label">Confirm screen</td>
          <td class="var-table-from"><tt>cancel_mouse*.clicked_name</tt>, <tt>cancel_mouse*.time</tt></td>
          <td class="var-table-def">The choice on the cancel screen and its time.</td>
        </tr>
      </tbody>
    </table>
  </div>
</details>
