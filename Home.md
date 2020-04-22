Rational Resources is inspired by Realistic Atmospheres made by OhioBob and operates on either the KSP Community Resource Pack or WBI Classic Stock. Rational Resources strips out the entirely random resource distributions and applies "distribution templates" (carefully configured groups of resource distributions) according to the logically expected class and composition of a body. While this mod is installed, un-configured bodies will have no resources at all except for a little Ore.

This mod enables planet makers to easily assign these distribution [templates](Templates) to their planet packs and skip the headaches of figuring out and writing the individual nodes themselves, and assorting all of their writings into several per-resource config files.

# Active Resources
With some partial respect to realism, this mod drastically reduces the presence of the stock **Ore** resource in order to starve the use of this omnipotent and exceedingly abstracted resource, and to encourage the use of the distinct and specialized resources, and to encourage creation and use of the part mods that revolve around these, namely Hydrolox and Methalox rocketry mods. Additionally, the active resource selection is tailored towards life support mods, making any configured planet pack easily compatible with Kerbalism and TAC, and beyond these, making any added stars fit for harvesting for exotic rocketry mods.  

#### Surface resources
![surface resources](https://i.imgur.com/dQF8YWG.jpg)
[Full view](https://i.imgur.com/dQF8YWG.jpg)

#### Exosphere/Low star orbit resources
![Sun resources](https://i.imgur.com/SNkT3O1.jpg)
[Full view](https://i.imgur.com/SNkT3O1.jpg)

# ISRU
With omnipotent Ore being stripped of its Godhood, the [ISRU chains](Resources) are proposed and encouraged for use by seasoned modders. Ore abundance is capped to 5% and its presence chance to 80%. It will be inconvenient for most players... but it will still be around.

# Propulsion
As of release 0.9.2, this mod provides [nuclear engines](Propulsion) to provide more use of the novelty propellants: **IntakeAtm, LqdAmmonia, LqdCO2, LqdHydrogen, LqdMethane.** These engines also exist to set a baseline for the same if these are created in other mods.

# Compatibility
Known planet packs that possess their own configurations for this mod:
* JNSQ

Planet packs configured from/within this mod:
* Beyond Home
* OPM

# Mods
Rational Resources is split into two mods as of v1.0.0 and features a few pseudo-mods or sub-mods, purpose-built for special use cases.

**Extras/** is not a mod in itself but a collection of optional extra configs for further enriching an ISRU game. It is positioned to exist outside of GameData as its effects are feature creep and not immediately important to the RR experience.
* **RR_Blacksmith.cfg**: This takes advantage of the two unused decks in the stock science lab, installing a "furnace" and providing a system for filling non-transferrable resources into the parts that hold them. It has its own [wiki page](Blacksmith) and initially only supports the following two resources. More may be added but won't be listed here:
  * Ablator (For trans-atmospheric vessels that try to reuse their heatshields);
  * SolidFuel (As an option for Extraplanetary Launchpads users. SRBs are spawned empty).
* **RR_EveLiquidFuelOcean.cfg**: This adds the stock LiquidFuel resource to Eve's ocean and its harvester option to the XM-G50 intake. It is widely suggested and supported that Eve's oceans consist of heavy hydrocarbons useful for rocketry. As no resource exists in stock or CRP which fit this profile, can be refined to produce LiquidFuel, or reasonably exist at a hotter inner rocky world, LiquidFuel itself is placed here.
* **RR_SSPXr_ContainerTypes.cfg**: This enables all of the resource-bearing parts in Stockalike Station Parts Expansion Redux to hold Rational Resources.
* **RR_StripStockConverters.cfg**: This removes all of the stock options from the Convert-O-Trons but does not affect the Drill-O-Matics.
* **RR_TankswitchExtras.cfg**: This defines and applies just one extra tank type to all tanks enabled to use RR tank switch options. It also serves as a template for users to create their own such configs. Note that it contains requirements for a planet pack and requires the next config to be present within GameData/. This may change soon­™.
* **RR_TankswitchForSquad.cfg** This is the core of the sub-mod `RationalResourcesSquad`.

## Core
**RationalResources** itself is only the resource placement system. It's compatible with both the **Community Resource Pack** and the **Classic Stock** alternative system owned by Angel-125 (maker of the Wild Blue Industries suite) and co-developed by myself. This is where the B9 tank type definitions, and the alteration to the resource selection in SCANsat's UI reside. The scanner parts, the experiment addition to the stock Narrowband Scanner, and OPM compatibility also exist here.

## Bonus
**RationalResourcesParts** contains all further parts added by Rational Resources (the nuclear jet and rockets, the box converters, clones of the bread tanks, and the exoscoop) and the patches that add options in the stock Convert-O-Trons, add harvester options to the stock XM-G50 intake, the Drill-O-Matics, and make the stock Ore tanks switchable between Ore and several other ISRU input resources. 
* This mod re-calibrates the small Convert-O-Tron to actually be playable, to  require 600kW of cooling and to operate at 25% the capacity of the large one. The reason it is unplayable is due to a half-baked design decision by RoverDude.

**RationalResourcesSquad** exists within Extras/RR_TankswitchForSquad.cfg and enables all of the stock fuel tanks to change between LFO, LF, oxidizer, Mono and Structural, and to receive the other RR-specific propellant options provided after them. Compatibility with Making History is not yet confirmed.

**RationalResourcesEasy** is "Easy Mode." Activate this by creating the path `GameData/RationalResourcesEasy/` or make an MM patch that declares this mod and runs as part of it `:FOR[RationalResourcesEasy]`. This sub-mod restores high Ore abundances to every world and cures the conflicting needs within players who really want to use Rational Resources but who also want Ore to remain highly abundant. (You weaklings. :P )

**RationalResourcesOverride** tells Rational Resources not to apply its presets to Sun and Kerbin. This sub-mod exists for use by planet packs that change these bodies to be very far from the usual yellow star with green planet, like a barycenter or black hole with arid red planet. Such planet packs are encouraged to include an MM patch that contains `:FOR[RationalResourcesOverride]`.