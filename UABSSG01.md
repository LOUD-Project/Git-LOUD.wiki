"Luminesc": Experimental Squareshield
----
<table align="right">
    <thead>
        <tr>
            <th align="left" colspan="2">
                <img align="left" src="icons/units/UABSSG01_icon.png" title="Luminesc unit icon" /><img align="right" src="icons/strategicicons/icon_structure4_shield_rest.png" title="icon_structure4_shield" />Luminesc<br />Experimental Squareshield
            </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align="right"><strong>Source:</strong></td>
            <td><a href="LOUD Unit Additions">LOUD Unit Additions</a></td>
        </tr>
        <tr>
            <td align="right"><strong>Unit ID:</strong></td>
            <td><a href="https://github.com/LOUD-Project/Git-LOUD/tree/master/gamedata/LOUD_Units/mods/LOUD Unit Additions/units/UABSSG01/UABSSG01_unit.bp"><code>uabssg01</code></a></td>
        </tr>
        <tr>
            <td align="right"><strong>Faction:</strong></td>
            <td><a href="_categories.AEON">Aeon</a></td>
        </tr>
        <tr>
            <td align="right"><strong>Tech level:</strong></td>
            <td><img src="icons/T4.png" title="Experimental" /> 4 (Experimental)</td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Health:</strong></td>
            <td><img src="icons/health.png" title="Health" /> 3000 (+10/s)</td>
        </tr>
        <tr>
            <td align="right"><strong>Armour:</strong></td>
            <td><code>Structure</code></td>
        </tr>
        <tr>
            <td align="right"><strong>Shield health:</strong></td>
            <td><img src="icons/shield.png" title="Shield" /> 37500 (+253/s)</td>
        </tr>
        <tr>
            <td align="right"><strong>Shield radius:</strong></td>
            <td> <span title="960 m, 0.60 mi">48 (0.96 km)</span></td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Population cost:</strong></td>
            <td><img src="icons/tank.png" title="Unit" /> 12</td>
        </tr>
        <tr>
            <td align="right"><strong>Energy cost:</strong></td>
            <td><img src="icons/energy.png" title="Energy" /> 360000</td>
        </tr>
        <tr>
            <td align="right"><strong>Mass cost:</strong></td>
            <td><img src="icons/mass.png" title="Mass" /> 22913</td>
        </tr>
        <tr>
            <td align="right"><strong>Build time:</strong></td>
            <td>36000 (<a href="#construction">Details</a>)</td>
        </tr>
        <tr>
            <td align="right"><strong>Maintenance cost:</strong></td>
            <td><img src="icons/energy.png" title="Energy" /> 5143/s</td>
        </tr>
        <tr>
            <td align="right"><strong>Build rate:</strong></td>
            <td><img src="icons/build.png" title="Build" /> 30</td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Vision radius:</strong></td>
            <td> <span title="0.20 km, 0.12 mi">10 (200 m)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Water vision radius:</strong></td>
            <td> <span title="0.20 km, 0.12 mi">10 (200 m)</span></td>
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
            <td align="right"><strong>Wreckage:</strong></td>
            <td><img src="icons/health.png" title="Health" /> 900<br /><img src="icons/mass.png" title="Mass" /> 1374.78<br /><img src="icons/energy.png" title="Energy" /> 10800</td>
        </tr>
    </tbody>
</table>

"Luminesc" is an Aeon structure unit included in *LOUD Unit Additions*.
It is classified as a experimental squareshield unit.
The build description for this unit is:

<blockquote>A base-sized shield. Requires large amounts of energy. Designed to act as an umbrella over a base, but not as a replacement for a proper bubble shield matrix. Upgradeable.</blockquote>

<details>
<summary>Contents</summary>

1. – <a href="#abilities">Abilities</a>
2. – <a href="#adjacency">Adjacency</a>
3. – <a href="#balance">Balance</a>
4. – <a href="#construction">Construction</a>
5. – <a href="#order-capabilities">Order capabilities</a>
6. – <a href="#engineering">Engineering</a>
</details>

### Abilities

* Square Shield
* Size not affected by storage

### Adjacency
This unit counts as `SIZE16` for adjacency effects from other structures. This theoretically means that it can be surrounded by exactly 16 structures the size of a standard tech 1 power generator, which is accurate; meaning it can get the maximum intended buff effects. 

### Balance
This unit has the following blueprint merge affecting it:
<details>
<summary>From <i>LOUD Integrated Storage</i></summary>
<p>
    <table>
        <tr><td align="center" colspan="2"><b>Economy</b></td></tr>
        <tr>
            <td align="right"><strong>Build Rate</strong></td>
            <td>25</td>
        </tr>
        <tr>
            <td align="right"><strong>Buildable<br />Category</strong></td>
            <td><code>uabssg02</code></td>
        </tr>
        <tr>
            <td align="right"><strong>Rebuild Bonus<br />Ids</strong></td>
            <td>
<code>uabssg01</code><br /><code>uabssg02</code></td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr><td align="center" colspan="2"><b>General</b></td></tr>
        <tr>
            <td align="right"><strong>Cap Cost</strong></td>
            <td>10</td>
        </tr>
        <tr><td align="center" colspan="2"><b>Command Caps</b></td></tr>
        <tr>
            <td align="right"><strong>RULEUCC Pause</strong></td>
            <td><code>true</code></td>
        </tr>
        <tr>
            <td align="right"><strong>RULEUCC Stop</strong></td>
            <td><code>true</code></td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Upgrades To</strong></td>
            <td>uabssg02</td>
        </tr>
    </table>
</p>
</details>


### Construction
Build times and rate include [EvenFlow](EvenFlow).
* <img src="icons/time.png" title="Time" /> 10:00 ‒ <img src="icons/energy.png" title="Energy" /> 600/s ‒ <img src="icons/mass.png" title="Mass" /> 38/s — Built by <a href="UAL0301">Tech 3 Support Armored Command Unit</a>
* <img src="icons/time.png" title="Time" /> 12:00 ‒ <img src="icons/energy.png" title="Energy" /> 500/s ‒ <img src="icons/mass.png" title="Mass" /> 32/s — Built by <a href="SSL0403">Experimental Reconstruction Engineer (Technology Reclaimer)</a>
* <img src="icons/time.png" title="Time" /> 40:00 ‒ <img src="icons/energy.png" title="Energy" /> 150/s ‒ <img src="icons/mass.png" title="Mass" /> 10/s — Built by <a href="SSA0001">Drone</a>
* <img src="icons/time.png" title="Time" /> 1:00:00 ‒ <img src="icons/energy.png" title="Energy" /> 100/s ‒ <img src="icons/mass.png" title="Mass" /> 6/s — Built by <a href="EAL0001">Armored Command Unit</a>
* <img src="icons/time.png" title="Time" /> 1:00:00 ‒ <img src="icons/energy.png" title="Energy" /> 100/s ‒ <img src="icons/mass.png" title="Mass" /> 6/s — Built by <a href="UAL0001">Armored Command Unit</a>

### Order capabilities
The following orders can be issued to the unit:
<table>
<td><img float="left" src="icons/orders/stop.png" title="Stop" /></td>
<tr>
<td><img float="left" src="icons/orders/shield-dome.png" title="Shield Dome Toggle
Turn the selected units shield dome on/off" /></td>
<td><img float="left" src="icons/orders/pause.png" title="Pause Construction
Pause/unpause current construction order" /></td>
</table>

### Engineering
It can be upgraded into the <a href="UABSSG02">Experimental Squareshield & Storage</a>.


<table align="center">
<td width="1215px">Categories : 
<a href="_categories.AEON">AEON</a> · 
<a href="_categories.EXPERIMENTAL">EXPERIMENTAL</a> · 
<a href="_categories.SHIELD">SHIELD</a> · 
<a href="_categories.STRUCTURE">STRUCTURE</a></td>
</table>
