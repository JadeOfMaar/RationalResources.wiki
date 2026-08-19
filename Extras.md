The various modlets contained within the Extras folder. Some are un-released, some are abandoned.

# Aluminium
> [!note]
> Currently phasing out (deprecated).

RR Aluminium toggles between the previously default condition of using the Metal resource to cover for Aluminium, and letting ISRU recipes and tank types explicitly provide and request Aluminium. It is now default that where fitting, Metal and Aluminium outputs will appear in a given recipe.

# Blacksmith
RR Blacksmith changes the stock science lab to include a metalwork facility which requires ElectricCharge and an engineer and produces **RR Work** resource and ThermalPower. These outputs are required by resource converters that are added to parts with non-transferrable resources. The consumption of these resources (specifically RR Work) by the parts holding non-transferrable resources embodies the idea of the engineer getting outside and replenishing these resources by hand. This mod is an alternative to requiring NF Electrical for the ability to refuel a nuclear reactor and destroy the waste. The resources in question are: EnrichedUranium, DepletedFuel, SolidFuel, Ablator.

Included is Blacksmith Family which divides the blacksmith system into the Blacksmith Furnace and Blacksmith Workshop and patches these into parts compatible with Extraplanetary Launchpads. Any EL-compatible smelter contribues ThermalPower and any EL workshop contributes RR Work.

# EL-CRP
> [!note]
> Fully Deprecated.

Replaced by EL Utilities.

# EL Utilities
RR EL Utilities causes EL-compatible recipes and tanks to use the CRP versions of EL's resources (Metal --> Metals; MetalOre --> MetallicOre) and installs or replaces some EL modules with System Heat Converter versions.

# Jet Family
RR Jet Family causes tagged air-breathing engines to be able to choose between LiquidFuel, LqdHydrogen and LqdMethane. If such engines are dual-mode with closed cycle that second mode is affected, however, fully closed cycle (single mode LFO engines) are not affected. Cryogenic Engines mod is two corners down and to the right.

# Nuclear Family
RR Nuclear Family causes tagged NTRs to be able to switch etween LqdHydrogen and a wide assortment of other propellants, trading Isp for thrust and (where fitting) ease of refueling. All engines lose the alternator module (if they have it) and gain two resource converters: The main core which sips on a granted EnrU supply and produces ThermalPower; the generator which sips on ThermalPower and produces ElectricCharge. All engines also gain System Heat integration (excluding the SystemHeatFissionReactor module). Several engine types (and the tags for them) are provided: Generic (LANTR/BNTR supported too); Gas Core; Fusion; Thermal Turbojet; Thermal Nozzle.

Nuclear Family also provides Fusion Family which grants a gear shifter via B9PS to certain fusion rocket engines. The gear shifter allows the engine to choose from 8 increments. The higher the gear, the lower the Isp, greater thrust and lower waste heat generation. Before the gear shifter applies, baseline Isp is buffed and baseline thrust is nerfed, making 1st gear much more like a screaming pressure cooker vs the 8th gear's cold power washer.

# Omnistorage
> [!warning]
> WIP and unreleased.

This causes tagged tanks (currently only stockalike Ore tanks) to use the WBI Omnistorage module for resource switching. It also implements a patch for resource volumes so their numbers in a given tank are, hopefully, sensible.

# RCS Family
RR RCS Family causes tagged RCS thrusters to have many fuel switching options. Its current effects are:
- Bi-propellant RCS selections are: LFO; Hydrolox; Kerolox.
- Mono-propellant RCS selections are: Hydrogen; Nitrogen; ArgonGas; XenonGas; Methane; Ammonia; Carbon Dioxide. Be warned, these are treated as cold-gas thrusters. Most options' Isp are pretty bad.

# Sandcastle
> [!warning]
> WIP and unreleased.

This mod seeks to introduce 3 or more resources for machine parts (with similar feel to ingredient parts in factory games) and causes parts, part categories and tech nodes to require them and possibly ingredient parts as with the consumption of the EVA Repair Kit to service the DLC experiments, making use of WBI Sandcastle's ability to enable such requirements.

# SSPXr Tanks
This mod provides RR options (mostly gaseous resources but also Metals and Rock) to SSPXr's tanks. These tanks are explicitly meant to not hold propellants so nothing else is added to them.

# Squad
RR Squad provides the bulk of RR propellant options to the stock tanks, the fuel tanks of many mods and ideally any tanks that use the stock manufacturer names. This works with and without CryoTanks being installed. Fuel switching also applies to engines with built-in tanks and which use the stock manufacturers. The examples of this are the Twin-boar LFB and the Restock+ Pug.

# TAC LS
RR TACLS causes some of the resource converters of TAC LS to produce proper, useful resources that are handwaved by that mod as the Waste resource. The changes:

| Resource converter | OG output | New output |
| -- | -- | -- |
| Sabatier Reactors | Oxygen + Waste | Water + Methane |
|Water Splitters  | Oxygen + Waste | Oxygen + Hydrogen |
| Carbon Extractor | Oxygen + Waste | Oxygen + Carbon |
| Air Filter | Oxygen (as converter) | Oxygen, Nitrogen, Water (as harvester) |