"Rocket Pad": Tech 3 Rocket System
----
<table align="right">
    <thead>
        <tr>
            <th align="left" colspan="2">
                <img align="left" title="Rocket Pad unit icon" src="icons/units/BRNT3PDRO_icon.png" />Rocket Pad<br />Tech 3 Rocket System
            </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align="right"><strong>Source:</strong></td>
            <td><a href="Total Mayhem for LOUD">Total Mayhem for<br />LOUD</a></td>
        </tr>
        <tr>
            <td align="right"><strong>Unit ID:</strong></td>
            <td><code>brnt3pdro</code></td>
        </tr>
        <tr>
            <td align="right"><strong>Faction:</strong></td>
            <td>UEF</td>
        </tr>
        <tr>
            <td align="right"><strong>Tech level:</strong></td>
            <td><img src="icons/T3.png" title="Tech 3" /> 3</td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Health:</strong></td>
            <td><img src="icons/health.png" title="Health" /> 2500 (+2/s)</td>
        </tr>
        <tr>
            <td align="right"><strong>Armour:</strong></td>
            <td><code>Structure</code></td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Energy cost:</strong></td>
            <td><img src="icons/energy.png" title="Energy" /> 40000</td>
        </tr>
        <tr>
            <td align="right"><strong>Mass cost:</strong></td>
            <td><img src="icons/mass.png" title="Mass" /> 3250</td>
        </tr>
        <tr>
            <td align="right"><strong>Build time:</strong></td>
            <td>2700 (<a href="#construction">Details</a>)</td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Vision radius:</strong></td>
            <td>28</td>
        </tr>
        <tr>
            <td align="right"><strong>Water vision radius:</strong></td>
            <td>10</td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Motion type:</strong></td>
            <td><code>RULEUMT_None</code></td>
        </tr>
        <tr>
            <td align="right"><strong>Buildable layers:</strong></td>
            <td>Land</td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Weapons:</strong></td>
            <td>1 (<a href="#weapons">Details</a>)</td>
        </tr>
        <tr>
            <td align="right"><strong>Wreckage:</strong></td>
            <td><img src="icons/health.png" title="Health" /> 2250<br /><img src="icons/mass.png" title="Mass" /> 2632.5<br /><img src="icons/energy.png" title="Energy" /> 18000</td>
        </tr>
    </tbody>
</table>

"Rocket Pad" is a UEF structure unit included in *Total Mayhem for LOUD*.
It is classified as a tech 3 rocket system unit.
<p><error:buildable unit with no build description></p>

<details>
<summary>Contents</summary>

1. – <a href="#adjacency">Adjacency</a>
2. – <a href="#construction">Construction</a>
3. – <a href="#order-capabilities">Order capabilities</a>
4. – <a href="#weapons">Weapons</a>
5. – <a href="#veteran-levels">Veteran levels</a>
</details>

### Adjacency
This unit counts as `SIZE4` for adjacency effects from other structures. This theoretically means that it can be surrounded by exactly 4 structures the size of a standard tech 1 power generator, which is accurate; meaning it can get the maximum intended buff effects. 

### Construction

* <img src="icons/time.png" title="Time" /> 00:45 ‒ <img src="icons/energy.png" title="Energy" /> 889/s ‒ <img src="icons/mass.png" title="Mass" /> 72/s — Built by <a href="UEL0301">Tech 3 Support Armored Command Unit</a>
* <img src="icons/time.png" title="Time" /> 03:00 ‒ <img src="icons/energy.png" title="Energy" /> 222/s ‒ <img src="icons/mass.png" title="Mass" /> 18/s — Built by <a href="UEL0309">Tech 3 Engineer</a>
* <img src="icons/time.png" title="Time" /> 02:30 ‒ <img src="icons/energy.png" title="Energy" /> 267/s ‒ <img src="icons/mass.png" title="Mass" /> 22/s — Built by <a href="SEL0319">Tech 3 Field Engineer</a>
* <img src="icons/time.png" title="Time" /> 00:54 ‒ <img src="icons/energy.png" title="Energy" /> 741/s ‒ <img src="icons/mass.png" title="Mass" /> 60/s — Built by <a href="SSL0403">Experimental Reconstruction Engineer</a>
* <img src="icons/time.png" title="Time" /> 03:00 ‒ <img src="icons/energy.png" title="Energy" /> 222/s ‒ <img src="icons/mass.png" title="Mass" /> 18/s — Built by <a href="SSA0001">Drone</a>
* <img src="icons/time.png" title="Time" /> 04:30 ‒ <img src="icons/energy.png" title="Energy" /> 148/s ‒ <img src="icons/mass.png" title="Mass" /> 12/s — Built by <a href="EEL0001">Armored Command Unit</a>
* <img src="icons/time.png" title="Time" /> 04:30 ‒ <img src="icons/energy.png" title="Energy" /> 148/s ‒ <img src="icons/mass.png" title="Mass" /> 12/s — Built by <a href="UEL0001">Armored Command Unit</a>

### Order capabilities
The following orders can be issued to the unit:
<table>
<td><img float="left" src="icons/orders/attack.png" title="Attack" /></td>
<td><img float="left" src="icons/orders/stop.png" title="Stop" /></td>
<td><img float="left" src="icons/orders/stand-ground.png" title="Fire State" /></td>
</table>

### Weapons
<details>
<summary>Heavy Rockets</summary>
<p>
    <table>
        <tr>
            <td align="right"><strong>Target type:</strong></td>
            <td><code>RULEWTT_Unit</code><br />(Anti-Surface)</td>
        </tr>
        <tr>
            <td align="right"><strong>Damage:</strong></td>
            <td>1000 <span title="Note: This doesn't count additional scripted effects, such as splintering projectiles, and variable scripted damage.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage radius:</strong></td>
            <td>3.5</td>
        </tr>
        <tr>
            <td align="right"><strong>Damage instances:</strong></td>
            <td>4 projectiles</td>
        </tr>
        <tr>
            <td align="right"><strong>Damage type:</strong></td>
            <td><code>Normal</code></td>
        </tr>
        <tr>
            <td align="right"><strong>Max range:</strong></td>
            <td>100</td>
        </tr>
        <tr>
            <td align="right"><strong>Min range:</strong></td>
            <td>24</td>
        </tr>
        <tr>
            <td align="right"><strong>Firing cycle:</strong></td>
            <td>Once every 1.0s <span title="Note: This doesn't count additional delays such as charging, reloading, and others.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Firing cost:</strong></td>
            <td><img src="icons/energy.png" title="Energy" /> 14100 (1856/s for 7.6s)</td>
        </tr>
        <tr>
            <td align="right"><strong>Flags:</strong></td>
            <td>Artillery shield blocks<br />Damage friendly</td>
        </tr>
    </table>
</p>
</details>


### Veteran levels
Note: Each veteran level buff replaces the previous by default; values are shown here as written.

1. 16 kills gives: <img src="icons/health.png" title="Health" /> +250
2. 32 kills gives: <img src="icons/health.png" title="Health" /> +500
3. 48 kills gives: <img src="icons/health.png" title="Health" /> +750
4. 64 kills gives: <img src="icons/health.png" title="Health" /> +1000
5. 80 kills gives: <img src="icons/health.png" title="Health" /> +1250

<table align="center">
<td width="1215px">Categories : 
<a href="_categories.UEF">UEF</a> · 
<a href="_categories.TECH3">TECH3</a> · 
<a href="_categories.DIRECTFIRE">DIRECTFIRE</a> · 
<a href="_categories.STRUCTURE">STRUCTURE</a></td>
</table>
