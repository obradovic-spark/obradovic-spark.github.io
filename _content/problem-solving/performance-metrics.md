Each attempt becomes one of three <hi>scores</hi>, and the session stores that score and the <hi>time</hi> on the attempt.

Metrics derived from the stored and processed variables include:

- <b>Solved:</b> <tt>solved</tt> is <tt>1</tt> when no egg was stuck at the end of the attempt.
- <b>Efficient:</b> <tt>efficient</tt> is <tt>1</tt> when the task marked the path as the efficient solution.
- <b>Score:</b> <tt>score</tt> is <tt>Failed to Solve</tt>, <tt>Solved Inefficiently</tt>, or <tt>Solved Efficiently</tt>. On the session row these sit in columns named <tt>cps_score_</tt> plus the attempt id.
- <b>Time:</b> <tt>cps_rt</tt> is the seconds from the trial start to the trial stop. The session row stores one <tt>cps_rt_</tt> column per attempt.

