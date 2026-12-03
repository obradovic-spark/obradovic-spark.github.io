<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Choice rows</span>
    <span class="var-group-blurb">Topic labels filled in, and the exit flag cleaned</span>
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
        <td class="var-table-section" rowspan="1"><span class="var-table-section-label">Choice rows</span></td>
        <td class="var-table-kind var-table-kind--recoded" rowspan="1">
          <div class="var-table-kind-stack" aria-label="Variables recoded">
            <span class="var-table-kind-label">Variables recoded</span>
          </div>
        </td>
        <td class="var-table-label">Topic after "tell me more"</td>
        <td class="var-table-from"><tt>el_topic_choice</tt>, <tt>el_subtopic_choice</tt></td>
        <td class="var-table-def">A <tt>tell_me_more</tt> row leaves the next topic blank. Processing copies the topic and subtopic onto that next row, then joins them as <tt>t3_st2</tt>. <tt>el_end_explore</tt> is kept as an integer.</td>
      </tr>
      <!--
      <tr>
        <td class="var-table-label">Asterisk</td>
        <td class="var-table-from"><tt>el_asterisk</tt></td>
        <td class="var-table-def">Any non-missing asterisk cell becomes <tt>1</tt>. <tt>el_end_explore</tt> is kept as an integer.</td>
      </tr>
      -->
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Session counts</span>
    <span class="var-group-blurb">How many choices, and where they landed</span>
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
        <td class="var-table-section" rowspan="3"><span class="var-table-section-label">Session counts</span></td>
        <td class="var-table-kind var-table-kind--created" rowspan="3">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Play time</td>
        <td class="var-table-from"><tt>el_play_time</tt></td>
        <td class="var-table-def">Seconds from the earliest start time to the latest stop time on the file.</td>
      </tr>
      <tr>
        <td class="var-table-label">Choice counts</td>
        <td class="var-table-from"><tt>el_count_choice</tt>, <tt>el_count_switch_topic</tt>, <tt>el_count_learn_more</tt>, <tt>el_count_repeat</tt></td>
        <td class="var-table-def">How many choices were made, how many asked for a new topic, how many asked to hear more, and how many asked to repeat the fact.</td>
      </tr>
      <tr>
        <td class="var-table-label">Topic counts</td>
        <td class="var-table-from"><tt>el_count_t1</tt> through <tt>el_count_t6</tt>, and <tt>el_count_t1_st1</tt> through <tt>el_count_t6_st4</tt></td>
        <td class="var-table-def">How many times each of the six topics was opened, and how many times each of its four subtopics was opened.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>
