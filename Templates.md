From the front page:

| Surface | Ocean | Atmosphere | Unique | Exo (Trace) |
| --- | --- | --- | --- | --- |
| Rock | Terra | Default (CO2-rich) | Eve | Rock |
| Rock-Metal | Nitrogen | Terra | Mun | Ice |
| Rock-Ice | Methane | Ice-Water (Thick, N2-rich) | Minmus | |
| Ice-Water | Ammonia | Ice-Water (Thin, CO2-rich) | Duna | |
| Ice-Methane | | Ice-Ammonia | |
| Ice-Nitrogen | | Ice-Methane | |
| | | Ice-Nitrogen | |
| | | Gas (Jovian) | |
| | | Gas (Uranian) | |
| | | Star (Population 1) | |
| | | Star (Population 2) | |
| | | Star (Population 3) | |

Each celestial body that is configured by Rational Resources is configured according to its expected composition class if it existed in a realistic universe. These classes are primarily influenced by the distance of the celestial from its star (if not a star) but are easily affected by variables, particularly, whether a given planet pack maker has chosen a given planet to be an odd-ball.

Each celestial has at least one template assigned to it. This template is either a **Surface** class (for any land-able world) or an **Atmosphere** class (for stars and gas giants). As shown in the table above, there are several sorts of classes:
## Surface
Primarily arranged by innermost (top) to outermost (bottom). Equivalently: the `Rock-X` ranges apply between Mercury through the real Asteroid Belt, and Moho through Dres; the `Ice-X` range applies to most moons of gas giants and any dwarf planets beyond them. Innermost planets can safely be expected to be richest in metals, radioactives, and silicates, meanwhile, proceeding outwards. hydrates, water and finally nitrogen become most abundant.

## Ocean 

## Atmosphere
The solid world atmosphere templates are listed from innermost to outermost, however, exceptions can easily exist. It should be noted that the ice series atmospheres are misnomers (except for Nitrogen): the resource that they are named for has frozen out of them and is no longer present. That resource should be accessible in the ground if the assigned surface template matches it.
* **Default** is primarily CO2 with a side of Nitrogen, Hydrogen and potentially Water. It is an interpretation of the most likely atmosphere combination to be found at exoplanets.
* **Terra** is the breathable/homeworld class.
* **Ice-Water (Thick Atmosphere)** is primarily Nitrogen with a fair presence of CO2 and Methane. Its use case is for Laythe-like worlds that are not breathable.
* **Ice-Water (Thin Atmosphere)** is primarily CO2 (where all the light gases have been stripped by solar wind and the body's magnetosphere was insufficient to hold onto them). Trace Oxygen is present but Nitrogen is absent. Its use case is for exotic, un-breathable, and possibly threatening ocean worlds or failed Terras on the verge of becoming air-less.
* **Ice-Ammonia** has the most diverse resource presence of the outer/colder planet atmo classes, seconded by **Ice-Water (Thick)**. As a misnomer, the Ammonia presence is actually nearly 0, but redeems itself with a modest presence of CO2 and Methane. The **Ice-Methane, Ice-Nitrogen** atmospheres are very bare with everything but Hydrogen having frozen out of them.
* **Gas (Jovian)** for warm-colored gas giants has fair Ammonia presence. Trace amounts of other resources do apply. This template includes its own exosphere configuration so no `Exo-X` templates should be applied to a gas giant.
* **Gas (Uranian)** for cool-colored gas giants has an equally fair Methane presence. Trace amounts of other resources do apply. This template includes its own exosphere configuration so no `Exo-X` templates should be applied to a gas giant.

## Exosphere

## Unique

