We suggest the following session-level metrics derived from the stored and processed variables:

<table class="metric-table">
  <tbody>
    <tr>
      <td class="metric-name">Total Play Time</td>
      <td class="metric-def">Total amount of time the child spends exploring the task (in seconds).</td>
    </tr>
    <tr>
      <td class="metric-name">Engagement</td>
      <td class="metric-def">Total number of interactions with the inputs.</td>
    </tr>
    <tr>
      <td class="metric-name">Exploration</td>
      <td class="metric-def">Mean across inputs of log(<i>n</i> + 1), where <i>n</i> is the number of times that input was visited. The +1 keeps the log defined when an input was never visited.</td>
    </tr>
    <tr>
      <td class="metric-name">Depth</td>
      <td class="metric-def">Number of outputs that were explored exhaustively (out of all outputs available).</td>
    </tr>
    <tr>
      <td class="metric-name">Breadth</td>
      <td class="metric-def">Number of different inputs that were used at least once (ranging from 0 to 7).</td>
    </tr>
    <tr>
      <td class="metric-name">Knowledge Test Accuracy</td>
      <td class="metric-def">Proportion of correct answers on the knowledge test.</td>
    </tr>
  </tbody>
</table>
