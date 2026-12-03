<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Situations and answers</span>
    <span class="var-group-blurb">The prompt, the set, and the place the child touched</span>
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
          <td class="var-table-label">Child ID</td>
          <td class="var-table-from"><tt>participant</tt></td>
          <td class="var-table-def">Checked against the filename id during processing.</td>
        </tr>
        <tr>
          <td class="var-table-label">Language</td>
          <td class="var-table-from"><tt>language</tt></td>
          <td class="var-table-def">The language recorded for the session.</td>
        </tr>
        <tr>
          <td class="var-table-label">Situation and set</td>
          <td class="var-table-from"><tt>cst_situation_label</tt>, <tt>cst_set</tt></td>
          <td class="var-table-def">The situation label, and set A or set B.</td>
        </tr>
        <tr>
          <td class="var-table-label">Prompt</td>
          <td class="var-table-from"><tt>cst_prompt_text</tt></td>
          <td class="var-table-def">The situation text read to the child.</td>
        </tr>
        <tr>
          <td class="var-table-label">Answer place and image</td>
          <td class="var-table-from"><tt>cst_afc_mouse.clicked_name</tt>, <tt>cst_answer_image</tt></td>
          <td class="var-table-def">The clicked box, and the answer image. Processing drops the image and does not use the logged answer text.</td>
        </tr>
        <tr>
          <td class="var-table-label">Timing</td>
          <td class="var-table-from"><tt>cst_trial.started</tt>, <tt>cst_trial.stopped</tt>, <tt>cst_afc_mouse.time</tt></td>
          <td class="var-table-def">When the situation opened, when it closed, and the time on the answer click.</td>
        </tr>
      </tbody>
    </table>
  </div>
</details>

<!-- Asterisk exit paths: hold for now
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
          <td class="var-table-from"><tt>cst_asterisk</tt>, <tt>cst_asterisk_rt</tt></td>
          <td class="var-table-def">An asterisk press and its time. Columns are added as missing when an older file does not have them. A press during the intro is marked when the value contains "intro".</td>
        </tr>
        <tr>
          <td class="var-table-label">Confirm screen</td>
          <td class="var-table-from"><tt>cancel_mouse.clicked_name</tt>, <tt>cancel_mouse.time</tt></td>
          <td class="var-table-def">The choice on the cancel screen and its time.</td>
        </tr>
      </tbody>
    </table>
  </div>
</details>
-->
