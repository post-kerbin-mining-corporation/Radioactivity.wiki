Radioactivity is very customizable by the end user or modder - here's how to do it.

## Changing Settings
Most if not all global settings in Radioactivity are contained in the settings cfg file documented here. The best way to change these is to target the with a ModuleManager patch.

## Adding Mod Support
The best way to add Radioactivity support to a mod is through ModuleManager patches that provide your parts with the appropriate modules for emitting and absorbing radiation. Documentation for the PartModules is provided [here](https://github.com/ChrisAdderley/Radioactivity/wiki/PartModules) for your use. 

###Important Guidelines

Limit the use of RadioactiveSink and RadioactiveSource modules as much as you can. Because all links must be calculated via raycasting, the performance overhead increases significantly with each additional link. This will manifest itself primarily by lag when ships are maneuvering near each other, as recalculations only need to occur when the positions of sources and sinks change. 

In general unless you have a very good reason for it (emissions from widely different areas of the part), do not put more than one RadioactiveSink or RadioactiveSource module on a part. The simulation is not accurate enough that a distance of less than 1m will make a huge difference

##Advanced

If the provided emitter and absorber modules do not accomplish your goals for your mod, you can implement your own using the provided interfaces, which are documented [here](https://github.com/ChrisAdderley/Radioactivity/wiki/Interfaces). 