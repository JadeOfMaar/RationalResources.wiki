The primary propellant combinations offered and encouraged by Rational Resources are **Hydrolox, Methalox, ArgonGas, XenonGas**.
The rocket propellants (**Hydrogen, Oxygen, Methane**) may or may not be readily available in their liquid form. When they are not, they must be converted from their gas forms. To achieve this requires the ❄️ **RR Boxed Compressor** part or equivalent converter modules. THese include compatible WBI Omniconverter devices and the KSPI-E Interstellar Refridgerator.
![Fridge chains](https://i.imgur.com/447UHcp.png)


## Hydrolox
**LqdHydrogen + Oxidizer** are produced either through the ❄️ **RR Boxed Compressor** part, from their respective gas inputs (**Hydrogen, Oxygen**) or through a **Convert-O-Tron** from the input resource **Water**, which can (when not readily available) be acquired from the **Hydrates** resource via the Hydrates Splitter module. The Convert-O-Tron does not produce these in gas form from water in order to spare players the truly needless step of refrigerating these resources (again), and precludes the need for converter modules to allow these resources to boil and become their gas forms in order to be used.
![Hydrolox A + B](https://i.imgur.com/3NDy1xL.png)
[Hydrolox complex full view](https://i.imgur.com/3NDy1xL.png)

## Methalox
**LqdMethane + Oxidizer** are produced through a **Convert-O-Tron** from the input resources: **LqdHydrogen** and **LqdCO2**. These are in turn, produced from their gas forms **Hydrogen** and **CarbonDioxide** through the ❄️ **RR Boxed Compressor**.
![Methalox](https://i.imgur.com/86Dzxex.png)

## Ammonia
Although not actively treated as a propellant, and having potential uses in life support systems, **Ammonia** is worth mentioning in detail. It is present in 2 ISRU chains, virtually 3.
* It is produced from **LqdNitrogen** and **LqdHydrogen** through a **Convert-O-Tron** 🔸 (see Orange paths).
* It can be separated to recover **LqdNitrogen** and **LqdHydrogen** through a **Convert-O-Tron** 🔸 (see Orange paths).
* It can be converted to create **MonoPropellant** with a side of **LqdHydrogen** 🔺 (see Red paths).
* Its components **LqdNitrogen** and **LqdHydrogen** can be sent through a **Convert-O-Tron** to produce **MonoPropellant** 💛 (see Yellow paths).
![Ammonia](https://i.imgur.com/1OU3sh1.png)
[Ammonia complex full-view](https://i.imgur.com/1OU3sh1.png)

## Hydrates
**Hydrates**, in itself, is not a propellant but is an abstract and an umbrella resource named for being a structure of Water molecules enclosing atoms or small molecules of other resources. The **Convert-O-Tron** gains a **Hydrates Splitter** converter which frees these resources and produces **Water, MetalOre/MetallicOre, ArgonGas**, **XenonGas** and **Oxygen**. It is not required to have a tank for each of these resources on a vessel which farms Hydrates. All of these outputs have the setting `DumpExcess = True` which means that whether their tanks are full, locked or absent, the converter will run until any resources without this setting do fill up.
![Hydrates Splitter](https://i.imgur.com/zTx7OVW.png)

Hydrates and Water have been found to be incredibly common in the solar system, from even being located in shadowed craters on Mercury, to the sub-surface oceans of the ice moons, to trace amounts within Jupiter, in mountains on Pluto, and the comets themselves which descend from the vast Kuiper Belt and just maybe even the Oort Cloud. 

A significant portion of the reason why **Ore** is nerfed by this mod is the fact that with so much of this kind of material everywhere, and the intense restraints on the presence and potential of Carbon, there is more reason to disallow the basic, stock gameplay convenience of LFO production and push players towards developing and using mods that do not rely on Ore and stock **LiquidFuel**.

## Carbon
**CarbonDioxide** is plentiful within reason. It is in Duna's crust, ice caps and atmosphere, in Eve's atmosphere, in the exosphere or trace atmosphere of air-less inner rocky worlds (see `ExoRock` template), and in trace amounts in the oceans of `IceMethane` class worlds. The **Convert-O-Tron** includes a **CO2 Splitter** which produces **Oxygen** from **CarbonDioxide**, and a **Carbon Extractor** option which accepts **Ore**.
![CO2 Splitter](https://i.imgur.com/YjhA0ZQ.png)

## Oxygen
**Oxygen** is plentiful within reason. It can be found on any world with the `AtmTerra` atmosphere template (therefore, any Kerbin-alike world), in trace amounts in the exosphere of air-less rocky worlds (see `ExoRock` template), in Kerbin's moons, in the crusts of `RockIce` class planets, and in trace amounts in the oceans of `IceNitrogen` class worlds. It may exist in Duna's atmosphere as well, after being confirmed to just barely exist in Mars' atmosphere.

## Nitrogen
**Nitrogen** is an immensely available and fairly valuable gaseous resource. It is plentiful in the crusts of the coldest of ice worlds, in the crust of Minmus, in every atmosphere except of gas giants, and may be the most likely substance to be found in the oceans of ice worlds if not water. Nitrogen is required by some life support mods and for producing **Ammonia** and **MonoPropellant**.