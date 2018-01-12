Use this mechanic to set or modify the caster MythicMobs max health.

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
          <td>mode</td>
          <td>m</td>
          <td>not using mode will set the max health<br /><i>ADD/MULTIPLY</i></td>
          <td></td>
        </tr>
        <tr>
          <td>amount</td>
          <td>a | health | h</td>
          <td>amount to set/add/multiply<br /><i>can be ranged</i></td>
          <td>20</td>
        </tr>
        <tr>
          <td>ignoremodifier</td>
          <td>im</td>
          <td>will ignore level health modifier</td>
          <td>true</td>
        </tr>
    </tbody>
</table>
----
==== Example ====
<pre>- setmobhealth{a=100}</pre>
''This will set the casters max health to 100.''