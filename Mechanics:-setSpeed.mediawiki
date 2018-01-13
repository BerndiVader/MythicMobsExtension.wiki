Use this mechanic to change the movement speed of the targeted non-player entity.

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
          <td>amount</td>
          <td>a</td>
          <td>value to set, default is the most common mob movement speed<br />can also be ranged seperated by "to"</td>
          <td>0.2</td>
        </tr>
    </tbody>
</table>
----
==== Example ====
<pre>- setspeed{a=0.23to0.33} @Self</pre>
''This will set the casters movement speed to random value between 0.23 and 0.33.''