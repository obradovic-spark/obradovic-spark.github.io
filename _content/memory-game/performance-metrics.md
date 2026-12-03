Finished trials become <hi>correct or incorrect</hi>, and the session sums those trials within the forward block and within the backward block.

Metrics derived from the stored and processed variables include:

- <b>Trial accuracy:</b> <tt>wm_trial_correct</tt> is <tt>1</tt> when the sequence the child entered matches <tt>wm_trial_target</tt>.
- <b>Tap accuracy:</b> <tt>wm_response_correct</tt> is <tt>1</tt> when one square matches its place in that target.
- <b>Practice:</b> <tt>wm_fp_correct</tt> and <tt>wm_bp_correct</tt> are <tt>1</tt> when any forward or backward practice trial was correct. <tt>wm_fp_num</tt> and <tt>wm_bp_num</tt> count those practice trials.
- <b>Test totals:</b> <tt>wm_ft_correct</tt> is the number of correct forward test trials. <tt>wm_bt_correct</tt> is the number of correct backward test trials.
- <b>Quitting:</b> A confirmed quit during the forward block removes the session from these totals. A confirmed quit during the backward block removes the backward rows and keeps the forward totals.
