Overview of the part modules for modders or tweakers

# Sinks

## RadioactiveSink

This module marks a specific part as a consumer of radiation. It should be added to any part you want to receive radiation effects. Usually you will only want one of these per part.

* _SinkID_: A string specifying an identifier for the sink, e.g. "Crew Cabin"
* _SinkTransformName_: A string specifying the name of the model Transform to be used for the absorber point. If not specified, will default to the part root. 
* _IconID_: An integer specifying the icon to be used for this sink on the Overlay

## Absorber Modules

### RadiationTracker
A simple module that tracks current and total radiation recieved. No effects.
### RadiationInstrument
A module that modifies the science return of science modules on the part based on radiation dose rate. 
### RadiationDroneCore
A module that modifies the SAS level of a probe core based on radiation dose rate. 
### RadiationShieldedCrewContainer

# Sources

## RadioactiveSource

## Emitter Modules

### RadioactiveEngine
### RadioactiveResource

# Other

### RadiationShadowShield

### RadiationParameters