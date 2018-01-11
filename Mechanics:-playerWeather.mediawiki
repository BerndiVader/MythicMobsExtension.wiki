Use this mechanic to change the weather and/or time for the targeted player/s only.

=== Attributes ===
<table>
    <thead>
        <tr>
          <th>Attribute</th>
          <th>Aliases</th>
          <th>Description</th>
          <th>Default</th>
        </tr>
    </thead>
    <tbody>
        <tr>
          <td>weather</td>
          <td>w</td>
          <td>weather type</td>
          <td>CLEAR</td>
        </tr>
        <tr>
          <td>time</td>
          <td>t</td>
          <td>minecraft time ticks</td>
          <td></td>
        </tr>
        <tr>
          <td>duration</td>
          <td>d</td>
          <td>how long the effect should last</td>
          <td>200</td>
        </tr>
    </tbody>
</table>
----
==== Example ====
<pre>- playerweather{w=DOWNFALL;time=18000;d=200} @PIR{r=10} ~onAttack</pre>
''This will change the weather and time for the players in a range of 10 blocks for 10 seconds.''