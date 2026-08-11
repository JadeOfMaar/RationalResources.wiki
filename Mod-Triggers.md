There is a set of somewhat hidden mod triggers that the player can use to activate settings that aren't broadly advertised. Create a folder directly in GameData with the name given (create `GameData/<TriggerName>/` or create a ModuleManager patch which contains `:FOR[<TriggerName>]`.)
The config needs to be a `.cfg` file which contains a dummy patch operation like this:
```c
DUMMYNODE {}

@DUMMYNODE:FOR[RationalResourcesNoCRP]
{
     modIsHappening = Yes
}
```

The triggers are listed here:

- `RationalResourcesAU`. This tells Rational Resources to ignore the stock planets when applying its templates. This is useful for planet mods which keep the stock planet names but change major details about them. Planet mods such as JNSQ or Techo's Stock Planet Revamp.
- `RationalResourcesEasy`. This restores high Ore abundances to every world and cures the conflicting needs within players who really want to use Rational Resources but who also want Ore to remain highly abundant. (You weaklings. :P )
- `RationalResourcesNoCRP`. This tells Rational Resources to ignore just the CRP templates and tells RationalResourcesCompanion not to provide its CRP functions. Classic Stock functions in RationalResourcesCompanion are now inactive unless this is called.
- `RationalResourcesOmniConverters`. This tells Rational Resources Companion to install into compatible refinery parts the WBI OmniConverter module which has slots for converter recipes and can be reconfigured in flight vs installing every recipe individually and spamming the PAW (Part Action Window). 
  - The mod `WBIResources` is required as it provides the part module.
- `RationalResourcesOverride`. This tells Rational Resources not to apply its presets to Sun and Kerbin. This exists for use by planet packs that change these bodies to be very far from the usual yellow star with green planet. This is useful to planet mods such as After Kerbin where Kerbin is a terraformed, oversized Duna and Sun is a red giant.
- `RationalResourcesTemplateCustom`. This tells Rational Resources to not load its built-in templates. This allows the player to define their own contents for each template.