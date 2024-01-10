From the front page. In-config template names are in code blocks and are identical to filenames except for the presence (or absence) of an underscore:

| Surface | Ocean | Atmosphere | Exo (Trace) |
| --- | --- | --- | --- |
| Rock `SrfRock` | Terra `OcnTerra` | Default (CO2-rich) `AtmDefault` | Fire `ExoFire` |
| Silica `SrfSilica` | Nitrogen `OcnNitrogen` | Terra `AtmTerra` | Rock `ExoRock` |
| Volcanic `SrfVulcan` | Methane `OcnMethane` | Volcanic `AtmVulcan` | Ice `ExoIce` |
| Rock-Metal `SrfRockMetal` | Ammonia `OcnAmmonia` | Steam (Pure) `AtmSteam` | None `ExoNone` |
| Rock-Ice `SrfRockIce` | Lava `OcnLava` | Steam (+CO2) `AtmSteamC` | |
| Ice-Water `SrfIceWater` | Warm Mud `OcnMudWarm` | Steam (+N2) `AtmSteamN` | |
| Ice-Methane `SrfIceMethane` | Frozen Mud `OcnMudCold` | Ice-Water (Thick, N2-rich) `AtmIceWaterThick` | |
| Ice-Nitrogen `SrfIceNitrogen` | Oxygen (Pure) `OcnOxygen` | Ice-Water (Thin, CO2-rich) `AtmIceWaterThin` | |
| Alumina `SrfAlumina` | Oxygen (+N2) `OcnOxygenN` | Ice-Ammonia `AtmIceAmmonia` | |
| Metal-Carbon `SrfMetalCarbon` | Oxygen (+CO2) `OcnOxygenC` | Ice-Methane `AtmIceMethane` | |
| Metal-Sulfur `SrfMetalSulfur` | Acid `OcnAcid` | Ice-Nitrogen `AtmIceNitrogen` | |
| Rock-Mineral `SrfRockMineral` | Heavy Hydrocarbon `OcnKerosene` | Oxygen `AtmOxygen` | |
| | | Acid (CO2) `AtmAcidC` | |
| | | Acid (N2) `AtmAcidN` | |
| | | Gas (Helium) `AtmGasHelium` | |
| | | Gas (Class I) `AtmGasI` | |
| | | Gas (Class II) `AtmGasII` | |
| | | Gas (Class III) `AtmGasIII` | |
| | | Gas (Class IV) `AtmGasIV` |
| | | Gas (Class V) `AtmGasIV` |
| | | Star (Population 1) `StarPop1` |
| | | Star (Population 2) `StarPop2` |
| | | Star (Population 3) `StarPop3` |
| | | Star (Dying Red Giant) `StarDyingRedGiant` |
| | | Star (Carbon) `StarCarbon` |
| | | Star (Neutron) `StarNeutron` |
| | | Black Hole `BlackHole` |
| | | Worm Hole `WormHole` |

Each celestial body that is configured by Rational Resources is configured according to its expected composition class if it existed in a realistic universe. These classes are primarily influenced by the distance of the celestial from its star (if not a star) but are easily affected by variables, particularly, whether a given planet pack maker has chosen a given planet to be an odd-ball.

Each celestial has at least one template assigned to it. This template is either a **Surface** class (for any land-able world) or an **Atmosphere** class (for stars and gas giants). As shown in the table above, there are several sorts of classes:
## Surface
These templates attempt to be arranged by most likely innermost world (top) to most likely outermost (bottom) but the arrangement only really applies to the Rock-Ice through Ice-Nitrogen templates by colder to coldest. The **Unique**  surface templates no longer exist as of release 1.18. They have been converted to general templates fit for use on any mod planets:
* **Alumina**, formerly the **Mun** template, works for any body which is pale and primarily composed of Aluminum Oxide(s).
* **Metal-Carbon**, formerly the **Duna** template, works for any body which is largely metal but is also a colder world and bound to contain lots of Carbon and Oxygen, unlike the intently warmer **Rock-Metal** template.
* **Metal-Sulfur**, formerly the **Minmus** template, is inspired by Iron(II) Sulfate and very sharply reflects the look, and by extension, the most plausible composition of that body. In spite of being a metal template, such a body is sufficiently rich in water-bearing material and nearly all other desireable mine-able resources.
* **Mineral**, formerly the **Eve** template, is a sister to the basic **Rock** template but emphasizes abundance of Minerals, Exotics, and raw Ore.

## Ocean
Ocean templates shouldn't need any introduction or elaboration. As per the available templates, the current ocean types, apart from Lava, are limited to Water, Ammonia, Carbon Dioxide, Methane and Nitrogen. This bunch includes some measure of Water and may also include traces of other cryogenic liquid resources. The lava template contains largely Rock, Carbonaceus, Metal and rare goods which can have a unique and strong appeal to miners. More templates may come.
* **Warm Mud** applies to planets which would at first fit the **Terra** template but whose lakes and oceans are heavily stained with loose dirt, rock etc from the crust.
* **Cold Mud** applies to ice worlds whose lakes and oceans are heavily stained by materials that have frozen and fallen from the atmosphere, and loose crustal material.
* **Oxygen** applies to the truly rare/exceptional body which happens to be able to achieve ownership of lakes or seas of Liquid Oxygen. The pure Oxygen template is expected to be used on worlds that have either no atmosphere, a Helium atmosphere or a pure Oxygen atmosphere.
* **OxygenN** adds a significant fraction of Nitrogen presence to the ocean. This template is expected to be used when the body has a Nitrogen atmosphere but by owning an Oxygen ocean, part of the atmosphere sublimates.
* **OxygenC** adds a significant fraction of Carbon Dioxide and traces of other resources to the ocean. This template is expected to be used when the body has a Carbon Dioxide atmosphere but by owning an Oxygen ocean, part of the atmosphere sublimates.
* **Acid** applies to worlds with oceans of corrosive material. These are actually highly diluted and will contain Water, Minerals, Rock and a few other resources.
* **Kerosene** applies to worlds that have heavy hydrocarbons (reflected in LiquidFuel) in their oceans, rather than lighter ones (LqdMethane) as the heavy ones easily remain liquid at high temperatures.

## Atmosphere
The solid world atmosphere templates attempt to be listed from innermost to outermost, however, exceptions can easily exist. It should be noted that the ice series atmospheres are misnomers (except for Nitrogen): the resource that they are named for has frozen out of them and is no longer present. That resource should be accessible in the ground if the assigned surface template matches it.
* **Default** is primarily CO2 with a side of Nitrogen, Hydrogen and potentially Water. It is an interpretation of the most likely atmosphere combination to be found at exoplanets.
* **Terra** is the breathable/homeworld class.
* **Vulcan** applies to highly volcanic worlds. There is a small Oxygen and Water presence but it is primarily Nitrogen and CO2. There is no actual Sulfur presence as no popular mod uses the resources for it or its compounds.
* **Steam** is near entirely water vapor with marginally abundant Oxygen within. Not enough to consider the atmosphere breathable. This and its variants include an exosphere template mainly featuring escaping Hydrogen.
* **SteamC** is half water vapor and half CO2. It has the least O2 and slightly more Methane.
* **SteamN** is half water vapor and half N2. There can be O2, but its amount is between those of the pure and the CO2 variant templates. Some Ammonia is present here as well.
* **Ice-Water (Thick Atmosphere)** is primarily Nitrogen with a fair presence of CO2 and Methane, and zero Oxygen. Its use case is for Laythe-like worlds that are not breathable.
* **Ice-Water (Thin Atmosphere)** is primarily CO2 (where all the light gases have been stripped by solar wind and the body's magnetosphere was insufficient to hold onto them). Trace Oxygen, just barely mine-able, is present but Nitrogen is absent. Its use case is for exotic, un-breathable, and possibly threatening ocean worlds or failed Terras on the verge of becoming air-less.
* **Ice-Ammonia** has the most diverse resource presence of the outer/colder planet atmo classes, seconded by **Ice-Water (Thick)**. As a misnomer, the Ammonia presence is actually nearly 0, but redeems itself with a modest presence of CO2 and Methane. The **Ice-Methane, Ice-Nitrogen** atmospheres are very bare with everything but Hydrogen having frozen out of them.
* **Oxygen** is an odd-ball configuration, highly unlikely to happen. It is 90% Oxygen with only traces of a small number of other resources. This template is not for use on gas giants.
* **AcidC** for corrosive material atmospheres but where the primary constituent resource is Carbon Dioxide.
* **AcidN** for corrosive material atmospheres but where the primary constituent resource is Nitrogen.
* **Gas (Helium)** for the unlikely gas giant composed primarily of Helium. Its primary traces are Hydrogen and Carbon Dioxide.
* **Gas (Class I)** for extremely cold, warm-colored gas giants which bear a fair Ammonia presence. Trace amounts of other resources do apply. This template includes its own exosphere configuration so no `Exo*` templates should be applied to a gas giant.
* **Gas (Class II)** cold, pale colored gas giants (see: [Sudarsky's Classification](https://en.wikipedia.org/wiki/Sudarsky%27s_gas_giant_classification)). They do not possess Ammonia but are rich in Water vapor clouds.
* **Gas (Class III)** for warm (temperate) but cool-colored, cloudless ice giants (see: [Sudarsky's Classification](https://en.wikipedia.org/wiki/Sudarsky%27s_gas_giant_classification)). They possess slightly more Hydrogen and much less of color-absorbent materials.
* **Gas (Class IV)** for very hot, dark colored (low albedo), and metal and silica-bearing gas giants.
* **Gas (Class V)** for glowing hot gas giants with more metal and silica.

## Stars
### Star Classes
The following templates apply to unique stars.
* **Hole (Black)** introduces an extreme Antimatter presence and a moderate presence of Hydrogen and Deuterium to black holes. This template adds to incentive to visit them. This template should not be added to super-massive black holes due to the stock bug mentioned above.
* **Hole (Worm)** primarily adds a small ExoticMatter presence to worm holes. Other trace resources can be found around them. Be careful not to get too ambitious farming the worm hole. Your craft may fall in to the other side.
* **Star (Carbon)** for Carbon Stars. These feature a high abundance of Carbon Dioxide within and beyond their atmospheres, and particularly strong resource abundances in space near them due to their age.
* **Star (Dying Red Giant)** for, well, dying red giant stars. Their exospheres may be un-playable or extremely unbalanced due to a stock limitation of how wide a resource band can get. Stars of this type are only known to occur in the planet pack, Galaxies Unbound
* **Star (Neutron)** is mostly identical to the Black Hole template, but has subtle differences, including an additional ExoticMatter presence.

### Star Population 
`StarPop*` series templates both fill a star's atmospheres and are exosphere templates, filling a band in "low star orbit" with *several* resources. These templates are built upon [Metallicity](https://en.wikipedia.org/wiki/Metallicity) and bring emphasis to the age of the universe when the configured star formed. Counter-intuitively, a higher number means a younger universe and likely an older star. 

Given the concept of Metallicity, some restrictions should be obeyed when configuring a star:
* Most if not all planet packs that exist in the "current day/contemporary age" time frame should only ever use **Population 1** `StarPop1`.
* Exceptions that do exist and would be encouraged to use **Population 2 or 3** are any planet pack that presents a star system which is incredibly old and incredibly far from the homeworld, and any planet pack that turns back time such as [Before Kerbin](https://forum.kerbalspaceprogram.com/index.php?/topic/164477-*/), made by [Linx](https://github.com/Gameslinx).

## Exosphere
These provide only exosphere bands-- resources that can be harvested while orbiting or landed at an airless world. They also add a crustal LqdHe3 presence. These are meant to only be applied to airless worlds as a number of the atmosphere templates will include their own exosphere placements.
* **Exo-Fire** is for airless lava worlds. It always adds Carbon Dioxide, Helium-3, Methane and Rock to near space with a high chance of crustal Helium-3.
* **Exo-Rock** is for airless rocky worlds, namely Moho. It always adds Carbon Dioxide, Helium-3, Rock and Water to near space with a high chance of crustal Helium-3.
* **Exo-Ice** is for airless ice worlds. It always adds Water, with a chance of Carbon Dioxide, Helium-3 and Nitrogen.
* **Exo-None** is for airless worlds that specifically cannot hold an exosphere. It's not required to apply this to every airless world that has no exosphere, but it is useful for worlds where it would be a good idea to make this absence clear, and is useful for the science results.

These atmosphere templates include exosphere templates: **AtmDefault, AtmIceWaterThick, AtmTerra, StarPop(x), Atm_Gas(x), Atm_Oxygen, Atm_Sulfur** but these do not: **Atm_IceWaterThin, Atm_IceAmmonia, Atm_IceMethane, Atm_IceNitrogen**. The planetary atmosphere templates typically contain just some combination of, but never most of these at once (Carbon Dioxide, Helium3, Nitrogen, Oxygen, Rock, Water), but the star templates introduce exo bands filled with nearly all of the resources that can be found in the atmospheres of solid worlds and gas giants, and exotics such as Antimatter, with respect to Metallicity, and consequently making it much more worthwhile to bring orbital resource scanners and harvesters into low orbit of any star.

# Config
To assign templates to a celestial body, simply look here: [SetTemplates_Planetary.cfg](https://github.com/JadeOfMaar/RationalResources/blob/master/GameData/RationalResources/Deployment/SetTemplates_Planetary.cfg). Kerbin, for example, has the following templates assigned: `SrfRock`, `AtmTerra`, `OcnTerra`; 
```
+PLANETARY_RESOURCE:HAS[#Tag[SrfRock]]:NEEDS[!RationalResourcesOverride]
{
	@PlanetName = Kerbin
	@Tag = Applied
}
+PLANETARY_RESOURCE:HAS[#Tag[AtmTerra]]:NEEDS[!RationalResourcesOverride]
{
	@PlanetName = Kerbin
	@Tag = Applied
}
+PLANETARY_RESOURCE:HAS[#Tag[OcnTerra]]:NEEDS[!RationalResourcesOverride]
{
	@PlanetName = Kerbin
	@Tag = Applied
}
+PLANETARY_RESOURCE:HAS[#Tag[AtmGasJovian]]
{
	@PlanetName = Jool
	@Tag = Applied
}
+PLANETARY_RESOURCE:HAS[#Tag[SrfRockIce]]
{
	@PlanetName = Laythe
	@Tag = Applied
}
+PLANETARY_RESOURCE:HAS[#Tag[AtmTerra]]
{
	@PlanetName = Laythe
	@Tag = Applied
}
+PLANETARY_RESOURCE:HAS[#Tag[OcnTerra]]
{
	@PlanetName = Laythe
	@Tag = Applied
}
+PLANETARY_RESOURCE:HAS[#Tag[SrfIceWater]]
{
	@PlanetName = Vall
	@Tag = Applied
}
+PLANETARY_RESOURCE:HAS[#Tag[ExoIce]]
{
	@PlanetName = Vall
	@Tag = Applied
}
```
* Laythe has `SrfRockIce`, `AtmTerra`, `OcnTerra`;
* Ike has `SrfRockIce`, `ExoRock`;
* Eeloo has `SrfIceMethane`, `ExoIce`.

When assigning templates, use the filenames (with underscore removed) of the **Atm*** , **Ocn***, **Srf***, **Exo*** configs as seen in the [CRP templates folder](https://github.com/JadeOfMaar/RationalResources/tree/master/GameData/RationalResources/CRP) or the names in code blocks in the table at the top of this page as values for the `#Tag` key in the `:HAS` block of the `+PLANETARY_RESOURCE{}` nodes that you set. Each of these files in the CRP folder is a collection of normal `PLANETARY_RESOURCE{}` nodes but tagged and sorted so that they are copied and linked as groups when you use the `+PLANETARY_RESOURCE` operation. This bulk copy of groups of nodes is what leads to the bloat of the ModuleManager.ConfigCache file as warned about in the README.


`RationalResourcesAU` is a placeholder mod that must be initialized by creating a folder with this name within `GameData/` or by setting an MM pass containing `:FOR[RationalResourcesAU]`. When this is activated, none of the stock planet templates will be observed by ModuleManager, saving on bloat. This option is provided for planet mods that rename or remove all of the stock planets.

`RationalResourcesOverride` is a placeholder mod that must be initialized by creating a folder with this name within `GameData/` or by setting an MM pass containing `:FOR[RationalResourcesOverride]`. When this is activated, Kerbin and Sun will not receive this mod's default templates. This allows for the conditions where a planet mod changes Kerbin and Sun drastically and the default templates no longer fit them. 

You are not to create any configs that use RationalResourcesOverride. It is only useful from within this mod's own configs.