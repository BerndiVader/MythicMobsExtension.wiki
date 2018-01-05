Use this mechanic to remove a meta tag from the target.<br /><br />
''Be careful with what metas you remove, because you can break stuff ;)''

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
          <td>meta</td>
          <td>m</td>
          <td>tag=tagname;value=tagvalue;type=tagtype''(BOOLEAN/NUMERIC/STRING)''</td>
          <td></td>
        </tr>
        <tr>
          <td>usecaster</td>
          <td>uc</td>
          <td>if set to true always sets the meta on the caster regardless of the targeter</td>
          <td>false</td>
        </tr>
    </tbody>
</table>
----
==== Example ====
<pre>- setmeta{meta="tag=lastdamagedentity;value=PLAYER;type=STRING";uc=true}</pre>
''This sets the lastdamagedentity tag on the caster to the value PLAYER as a STRING type.''
<br />
<pre>- setmeta{meta="tag=hasBow;value=true;type=BOOLEAN"}</pre>
''This sets the tag hasBow to true.''