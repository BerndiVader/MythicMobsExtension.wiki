Use this mechanic to draw a line of particles between the caster and a target.

It works the same way as the <a href="http://www.mythicmobs.net/manual/doku.php/skills/effects/particleline">particleline from MythicMobs</a> with these additions:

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
          <td>ystartoffset</td>
          <td>ys</td>
          <td>height offset at the caster</td>
          <td>0</td>
        </tr>
        <tr>
          <td>vdestoffset</td>
          <td>vd</td>
          <td>vertical offset at the target</td>
          <td>0</td>
        </tr>
        <tr>
          <td>ignoredestoffsetyaw</td>
          <td>idoy</td>
          <td>if used the yaw of the target will be ignored</td>
          <td>false</td>
        </tr>
    </tbody>
</table>
----
==== Example ====
<pre>- customparticleline{particle=reddust;amount=5;color=#feff90;ys=2.5;vd=1.0;hd=-1.0;idoy=true;distanceBetween=0.5;tyo=1.25} @pir{r=10} ~onTimer:5</pre>