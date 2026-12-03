Each scored row keeps the task's <hi>correct flag</hi>, and the twelve test flags are averaged only when all twelve are present.

<note>The pipeline notes that practice rows do not have a correct place, and that the practice correct flag may not be right. It also notes that a response which starts with an audio replay does not move the trial number forward.</note>

Metrics derived from the stored and processed variables include:

- <b>Practice:</b> <tt>emt_correct_p1</tt> and <tt>emt_correct_p2</tt>. Each is written only when that practice number appears on exactly one row.
- <b>Test items:</b> <tt>emt_correct_t1</tt> through <tt>emt_correct_t12</tt>. These are rows with no practice number and a correct flag.
- <b>Accuracy:</b> <tt>emt_acc</tt> is the mean of those twelve flags, rounded to three decimals. It stays missing unless every test item has a score. Practice is not in the mean.
- <b>Response time:</b> <tt>emt_rt</tt> is <tt>emt_time_end</tt> minus <tt>emt_time_start</tt>, in seconds. <!-- On an asterisk press, the correct flag, the correct place, and this time are cleared. -->
- <b>Audio replay:</b> <tt>emt_replay_audio</tt> is <tt>1</tt> when the click name contains "speaker". A press under 0.005 seconds is dropped when the row has no correct picture.
