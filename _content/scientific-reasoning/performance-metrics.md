<table class="metric-table">
  <tbody>
    <tr>
      <td class="metric-name">Item score</td>
      <td class="metric-def">
        <p class="metric-def-lead">Item score (<tt>sr_acc</tt>) marks each answered question as correct (<tt>1</tt>) or incorrect (<tt>0</tt>). Unanswered items stay missing. How correct is decided depends on the item type:</p>
        <table class="metric-inset-table">
          <thead>
            <tr>
              <th scope="col">Select-all</th>
              <th scope="col">Scene-selection</th>
              <th scope="col">Four-choice</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>Correct only when every target is selected (no omissions) and no distractor is selected (no wrong selections).</td>
              <td>Correct when the object selected matches the answer key.</td>
              <td>Correct when the clicked picture sits in the keyed place (<tt>far_left</tt>, <tt>middle_left</tt>, <tt>middle_right</tt>, or <tt>far_right</tt>).</td>
            </tr>
          </tbody>
        </table>
      </td>
    </tr>
    <tr>
      <td class="metric-name">Response time</td>
      <td class="metric-def">
        <ul class="metric-def-list">
          <li><b>Four-choice</b> (<tt>scir_afc_rt</tt>, saved as the item's <tt>_rt</tt> column, e.g. <tt>b4_q3_rt</tt>): last click, counted from when the pictures become clickable after the option audio. A replay adds the time of that replay to the click.</li>
          <li><b>Scene-selection</b> (<tt>scir_submit_rt</tt>; older files use <tt>scir_trial_rt</tt>, saved as the item's <tt>_rt</tt> column): submit-arrow press, in seconds since that screen started. Plant taps themselves are stored in <tt>scir_selection_rt</tt> and <tt>scir_selection_4_rt</tt>.</li>
          <li><b>Select-all</b> (<tt>scir_submit_rt</tt>, saved as the item's <tt>_rt</tt> column): the same submit-arrow press.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td class="metric-name">Time on the task</td>
      <td class="metric-def">
        <ul class="metric-def-list">
          <li><b><tt>total_time</tt></b>: span from the first timed start to the last timed end, including intro screens</li>
          <li><b><tt>total_rt</tt></b>: sum of time on item screens only</li>
          <li><b><tt>b1_rt</tt></b> through <b><tt>b6_rt</tt></b>: that item-screen sum within each block</li>
        </ul>
        <p class="metric-def-note">These measure how long the screens were up. The click and submit times are the item <tt>_rt</tt> columns above.</p>
      </td>
    </tr>
  </tbody>
</table>
