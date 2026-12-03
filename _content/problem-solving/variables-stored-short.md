<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Puzzle attempts</span>
    <span class="var-group-blurb">The path, the buttons, and the task's solution flags</span>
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
          <td class="var-table-def">On a mega-task file, rows kept for this task contain <tt>problem solving</tt>.</td>
        </tr>
        <tr>
          <td class="var-table-label">Block and trial</td>
          <td class="var-table-from"><tt>this_block</tt>, <tt>this_trial</tt></td>
          <td class="var-table-def">Puzzle block, and the trial label including the attempt letter.</td>
        </tr>
        <tr>
          <td class="var-table-label">Buttons</td>
          <td class="var-table-from"><tt>cps_mouse.clicked_name</tt>, <tt>cps_mouse.time</tt></td>
          <td class="var-table-def">Buttons pressed on the attempt, and their times.</td>
        </tr>
        <tr>
          <td class="var-table-label">Paths</td>
          <td class="var-table-from"><tt>cps_chicken_path</tt>, <tt>cps_egg1_path</tt>, <tt>cps_egg2_path</tt></td>
          <td class="var-table-def">Positions of the chicken and the two eggs across the attempt.</td>
        </tr>
        <tr>
          <td class="var-table-label">Start and nests</td>
          <td class="var-table-from"><tt>cps_chicken_start_location</tt>, <tt>cps_egg1_start_location</tt>, <tt>cps_egg2_start_location</tt>, <tt>cps_nest1_location</tt>, <tt>cps_nest2_location</tt></td>
          <td class="var-table-def">Where the chicken and the eggs began, and where the nests sit.</td>
        </tr>
        <tr>
          <td class="var-table-label">Solution flags</td>
          <td class="var-table-from"><tt>cps_egg_stuck</tt>, <tt>cps_efficient_solution</tt></td>
          <td class="var-table-def">Whether an egg was stuck at the end, and whether the task marked the path as efficient.</td>
        </tr>
        <tr>
          <td class="var-table-label">Attempt timing</td>
          <td class="var-table-from"><tt>cps_trial.started</tt>, <tt>cps_trial.stopped</tt></td>
          <td class="var-table-def">Clock time when the attempt opened and when it closed.</td>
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
          <td class="var-table-from"><tt>cps_asterisk</tt>, <tt>cps_asterisk_rt</tt></td>
          <td class="var-table-def">An asterisk press and its time.</td>
        </tr>
        <tr>
          <td class="var-table-label">Confirm screen</td>
          <td class="var-table-from"><tt>cancel_mouse*.clicked_name</tt>, <tt>cancel_mouse*.time</tt></td>
          <td class="var-table-def">The choice on the cancel screen and its time. These columns are collapsed into one press and one time.</td>
        </tr>
      </tbody>
    </table>
  </div>
</details>
