Use this mechanic to change the display of a existing healthbar.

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
          <td>display</td>
          <td>d</td>
          <td>free textline that will be shown, use $h as a health variable, also supports colorcodes</td>
          <td></td>
        </tr>
    </tbody>
</table>
----
==== Example ====
<pre>- changehealthbar{d="&#91&4&gt;&gt;&gt;&r$h&4&lt;&lt;&lt;&r&#93;"} @Self ~onDamaged</pre>
''This will change the existing healthbar when the mob gets damaged.'' 