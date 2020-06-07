**Military forces**, added to the Generator in [version 1.3](https://github.com/Azgaar/Fantasy-Map-Generator/wiki/Changelog), allows to view auto-generated and setup custom regiments for states. Generation is based on population, land possessions and cultural specific, climate, diplomacy and other factors. The process is cell-based, but aggregated to Regiments level for usability purposes.

Generation rules, unit types and regiments themselves are editable and customizable. You can add fantasy, modern or ancient units, change parameters and re-generate military to let generator automatically recreate regiments. Changes specific to state or culture can be done manually on regiments level.

Regiments are displayed as state-colored boxes in a separate layer called _Military_ (<kbd>M</kbd> to toggle). To edit specific Regiment click on its box. To open Military overview screen go to _Tools_ and click on _Military_ (hotkey: <kbd>Shift</kbd> + <kbd>M</kbd>).

## Military options
dd

## Generation logic
For each state _War Alert_ is getting calculated. It shows how much state is willing to wage a war. War Alert acts as a modifier to all military forces of the state. For example if state has 1000 infantry generated and War Alert is 2, total infantry number will be 2000. War Alert rate is a combination of _Expansion Fulfillment_ (State Expansionism / State Area) and _Diplomatic alert_ (rate of diplomatic relations). It means that expansionist states with relatively small area get higher War Alert rate than big states will moderate expansionism. Diplomatic alert is a sum of relations rates, where bad relations increase the value, while good decrease it. Diplomatic alert is calculated separately for neighboring and all states, so relations with neighbors have more impact on War Alert. Diplomatic relations modifiers are:

`Ally: -0.2, Friendly: -0.1, Neutral: 0, Suspicion: 0.1, Enemy: 1, Unknown: 0, Rival: 0.5, Vassal: 0.5, Suzerain: -0.5`

The next step is to calculate troops number for each cell and burg. Calculation is done separately for every unit, considering unit percentage that is set in military options, state modifier calculated above and hard-coded unit type modifier. For example mounted units have x3 modifier in cells with nomadic biomes, while their number is reduced in highlands. The formula is:

`Troops = Population / 100 * Unit_percentage * State_mod * Unit_mod * Population_rate`

Hard-coded units modifiers are:

|               | Melee | Ranged | Mounted | Machinery | Armored | Magical | Naval | Aviation |
|---------------|-------|--------|---------|-----------|---------|---------|-------|----------|
| Nomadic cell  |  0.2  |   0.5  |    3    |    0.4    |   1.6   |   0.5   |  0.3  |     1    |
| Wetland cell  |  1.2  |   1.4  |   0.3   |    1.2    |   0.2   |   0.5   |  1.2  |    0.5   |
| Highland cell |  1.2  |   1.6  |   0.3   |     3     |   0.8   |    2    |  0.3  |    0.3   |
| Nomadic burg  |  0.3  |   0.8  |    3    |    0.4    |   1.6   |   0.5   |  0.3  |     1    |
| Wetland burg  |  1.2  |   1.2  |   0.2   |    1.2    |   0.2   |   0.5   |  1.2  |    0.5   |
| Highland burg |  1.2  |    2   |   0.3   |     3     |   0.8   |    2    |  0.3  |    0.3   |

Here are troops number for 10000 population if standard units options and population rate are applied:

|               | Melee | Ranged | Mounted | Machinery | Naval |
|---------------|-------|--------|---------|-----------|-------|
| Generic cell  |   25  |   12   |    12   |     0     |   0   |
| Nomadic cell  |   5   |    6   |    36   |     0     |   0   |
| Wetland cell  |   30  |   17   |    4    |     0     |   0   |
| Highland cell |   30  |   19   |    4    |     0     |   0   |
| Generic burg  |   20  |   20   |    3    |     3     |   1   |
| Nomadic burg  |   6   |   16   |    9    |     1     |   0   |
| Wetland burg  |   24  |   24   |    1    |     4     |   1   |
| Highland burg |   24  |   40   |    1    |     9     |   0   |

_Naval_ units also require burg to be a port. 

## Military overview
![](https://cdn.discordapp.com/attachments/587406457725779968/719203701180596779/military_overview.png)

## Regiment Editor