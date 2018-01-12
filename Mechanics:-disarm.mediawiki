Use this mechanic to disarm the target.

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
          <td>duration</td>
          <td>d</td>
          <td>time in ticks the target is disarmed<br /><i>will put the weapon of a player in the first free inventory slot, wont work if the player is fully loaded<br />non player entities will have their weapon removed for the duration in ticks</i></td>
          <td>180</td>
        </tr>
    </tbody>
</table>
----
==== Example ====
<pre>- disarm{d=100} @Target</pre>
''This will disarm the target for 5 seconds.''