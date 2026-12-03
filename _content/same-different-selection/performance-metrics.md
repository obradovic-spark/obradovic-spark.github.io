Knowledge-test touches become <hi>accuracy</hi>, and each matching trial becomes a <hi>trial score</hi> and a <hi>partial-credit score</hi>. The session also records <hi>how far the child got</hi>.

Metrics derived from the stored and processed variables include:

- <b>Knowledge-test accuracy:</b> First-try accuracy (<tt>sds_kt1_acc_first</tt>, <tt>sds_kt2_acc_first</tt>) and accuracy that counts a correct second try (<tt>sds_kt1_acc_any</tt>, <tt>sds_kt2_acc_any</tt>). Item columns are <tt>sds_kt1_q1</tt> through <tt>sds_kt1_q9</tt> and <tt>sds_kt2_q1</tt> through <tt>sds_kt2_q10</tt>.
- <b>Trial score:</b> <tt>PerfTrial</tt> is <tt>1</tt> only when every required match on that trial was accepted, none of those pairs was a repeat, and the trial has the full match count (2 on practice and the 3-card block, 3 on the 4-card block, 4 on the 5-card block).
- <b>Partial credit:</b> <tt>PartCred</tt> gives one point for each accepted pair and one more point for each unique accepted pair. Three unique matches on a 4-card trial score 6.
- <b>Block means:</b> <tt>sds_b2p</tt>, <tt>sds_b2</tt>, <tt>sds_b3</tt>, and <tt>sds_b4</tt> for practice, the 3-card block, the 4-card block, and the 5-card block.
- <b>Advance:</b> <tt>cards4_complete</tt> is 1 after 18 scored matches on the 4-card block. <tt>advance_rule_any</tt> and <tt>advance_rule_unique</tt> also need a mean of at least 0.66. <tt>advanced_cards5</tt> is 1 when the 5-card block was opened.
