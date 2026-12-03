<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Knowledge tests</span>
    <span class="var-group-blurb">Named prompt, the card that was touched, and a 0/1 score</span>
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
        <td class="var-table-section" rowspan="7"><span class="var-table-section-label">Knowledge tests</span></td>
        <td class="var-table-kind var-table-kind--recoded" rowspan="2">
          <div class="var-table-kind-stack" aria-label="Variables recoded">
            <span class="var-table-kind-label">Variables recoded</span>
          </div>
        </td>
        <td class="var-table-label">KT1 accuracy</td>
        <td class="var-table-from"><tt>accuracy</tt></td>
        <td class="var-table-def">The task flag, kept as <tt>1</tt> or <tt>0</tt> after the press is checked against the correct picture. A speaker or exit press has no score.</td>
      </tr>
      <tr>
        <td class="var-table-label">KT2 card name</td>
        <td class="var-table-from"><tt>clicked_image</tt></td>
        <td class="var-table-def">Quantity words are rewritten (<tt>small</tt> becomes <tt>1</tt>) and the background is attached, as in <tt>1gst_black</tt>.</td>
      </tr>
      <tr class="var-table-kind-start">
        <td class="var-table-kind var-table-kind--created" rowspan="5">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Prompt label</td>
        <td class="var-table-from"><tt>prompt_key</tt></td>
        <td class="var-table-def">Shared English and Spanish wording mapped to one label, such as <tt>Yellow</tt> or <tt>One star</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Language</td>
        <td class="var-table-from"><tt>language</tt></td>
        <td class="var-table-def">English or Spanish, read from the prompt sentence.</td>
      </tr>
      <tr>
        <td class="var-table-label">Attempt</td>
        <td class="var-table-from"><tt>attempt</tt></td>
        <td class="var-table-def"><tt>1</tt> on the first try and <tt>2</tt> on the second try of the same item.</td>
      </tr>
      <tr>
        <td class="var-table-label">KT2 accuracy</td>
        <td class="var-table-from"><tt>accuracy</tt></td>
        <td class="var-table-def"><tt>1</tt> when the touched card contains the named figure or the named background. The task does not store a 0/1 flag for this test.</td>
      </tr>
      <tr>
        <td class="var-table-label">Item scores</td>
        <td class="var-table-from"><tt>sds_kt1_q1</tt> through <tt>sds_kt1_q9</tt>, <tt>sds_kt2_q1</tt> through <tt>sds_kt2_q10</tt></td>
        <td class="var-table-def">First-try accuracy, one column per item, on the session row.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Matching pairs</span>
    <span class="var-group-blurb">The two cards in a pair, and whether that pair counts</span>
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
        <td class="var-table-section" rowspan="6"><span class="var-table-section-label">Matching pairs</span></td>
        <td class="var-table-kind var-table-kind--recoded" rowspan="1">
          <div class="var-table-kind-stack" aria-label="Variables recoded">
            <span class="var-table-kind-label">Variables recoded</span>
          </div>
        </td>
        <td class="var-table-label">Click list</td>
        <td class="var-table-from"><tt>raw_click</tt></td>
        <td class="var-table-def">Press names cleaned to screen places. On the 4-card block, <tt>center1</tt> is <tt>center_left</tt> and <tt>center2</tt> is <tt>center_right</tt>.</td>
      </tr>
      <tr class="var-table-kind-start">
        <td class="var-table-kind var-table-kind--created" rowspan="5">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">The pair</td>
        <td class="var-table-from"><tt>pos_1</tt>, <tt>pos_2</tt>, <tt>image_1</tt>, <tt>image_2</tt></td>
        <td class="var-table-def">The two cards in press order, not left to right. Practice can drop a card that was turned off.</td>
      </tr>
      <tr>
        <td class="var-table-label">Accepted pair</td>
        <td class="var-table-from"><tt>task_correct</tt></td>
        <td class="var-table-def">On the test blocks this is the task flag. On practice it is <tt>1</tt> when the two cards share a feature and that pair has not already been accepted.</td>
      </tr>
      <tr>
        <td class="var-table-label">Shared feature</td>
        <td class="var-table-from"><tt>match</tt>, <tt>shares_dimension</tt>, <tt>param_used</tt></td>
        <td class="var-table-def">Whether the two cards share a feature, and which feature the task used when it accepted the pair.</td>
      </tr>
      <tr>
        <td class="var-table-label">Repeats</td>
        <td class="var-table-from"><tt>pair_repeat</tt>, <tt>repeat_match</tt>, <tt>repeat_wrong</tt></td>
        <td class="var-table-def">The same two cards chosen again, split into a repeated match and a repeated miss.</td>
      </tr>
      <tr>
        <td class="var-table-label">Speaker and exit</td>
        <td class="var-table-from"><tt>speaker_click</tt>, <tt>exit_click</tt>, <tt>exit_end</tt></td>
        <td class="var-table-def">A replay of the prompt, and an exit choice that left the task. <!-- Asterisk press wording held for now. --></td>
      </tr>
      </tbody>
    </table>
  </div>
</details>

<details class="io-map-panel var-group">
  <summary class="var-group-heading">
    <span class="io-map-mark" aria-hidden="true"></span>
    <span class="var-group-title">Session scores</span>
    <span class="var-group-blurb">How far the child got, and the scores for each block</span>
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
        <td class="var-table-section" rowspan="5"><span class="var-table-section-label">Session scores</span></td>
        <td class="var-table-kind var-table-kind--created" rowspan="5">
          <div class="var-table-kind-stack" aria-label="Variables created">
            <span class="var-table-kind-label">Variables created</span>
          </div>
        </td>
        <td class="var-table-label">Last stage</td>
        <td class="var-table-from"><tt>sds_last_stage</tt></td>
        <td class="var-table-def">Furthest stage with at least one row: <tt>kt1</tt>, <tt>practice</tt>, <tt>cards3</tt>, <tt>kt2</tt>, <tt>cards4</tt>, or <tt>cards5</tt>.</td>
      </tr>
      <tr>
        <td class="var-table-label">Left the task</td>
        <td class="var-table-from"><tt>sds_exit</tt>, <tt>sds_exit_label</tt></td>
        <td class="var-table-def"><tt>1</tt> when an <!-- asterisk --> exit choice closed the task. A return from the menu does not count.</td>
      </tr>
      <tr>
        <td class="var-table-label">Knowledge-test accuracy</td>
        <td class="var-table-from"><tt>sds_kt1_acc_first</tt>, <tt>sds_kt1_acc_any</tt>, and the <tt>kt2</tt> pair</td>
        <td class="var-table-def">Mean on the first try, and mean counting a later correct try.</td>
      </tr>
      <tr>
        <td class="var-table-label">Block counts</td>
        <td class="var-table-from"><tt>sds_n_cards4_matches</tt> and the matching counts</td>
        <td class="var-table-def">Trials, matches, accepted pairs, repeats, and misses for practice and for each test block.</td>
      </tr>
      <tr>
        <td class="var-table-label">Advance flags</td>
        <td class="var-table-from"><tt>cards4_complete</tt>, <tt>advance_rule_any</tt>, <tt>advance_rule_unique</tt>, <tt>advanced_cards5</tt></td>
        <td class="var-table-def">A finished 4-card block is 18 scored matches. The advance rules also need a mean of at least 0.66, with repeats kept or dropped. <tt>advanced_cards5</tt> is 1 when the 5-card block was opened.</td>
      </tr>
      </tbody>
    </table>
  </div>
</details>
