Overview of the part modules for modders or tweakers

# Sinks

## RadioactiveSink

This module marks a specific part as a consumer of radiation. It should be added to any part you want to receive radiation effects. Usually you will only want one of these per part.

* **SinkID**: A string specifying an identifier for the sink, e.g. "Crew Cabin"
* **SinkTransformName**: A string specifying the name of the model Transform to be used for the absorber point. If not specified, will default to the part root. 
* **IconID**: An integer specifying the icon to be used for this sink on the Overlay

## Absorber Modules

### RadiationTracker
A module that tracks current radiation dose rate and total radiation dose. No effects.
* **AbsorberID**: a string specifying the SinkID of the RadioactiveSink to use

### RadiationInstrument
A module that modifies the science return of science modules on the part based on radiation dose rate. 
* **AbsorberID**: a string specifying the SinkID of the RadioactiveSink to use

### RadiationDroneCore
A module that modifies the SAS level of a probe core based on radiation dose rate. 
* **AbsorberID**: a string specifying the SinkID of the RadioactiveSink to use

### RadiationShieldedCrewContainer
A module that irradiates crew members in the current part based on the radiation dose rate. Provides a scalar for shielding. 
* **AbsorberID**: a string specifying the SinkID of the RadioactiveSink to use

# Sources

## RadioactiveSource

## Emitter Modules

### RadioactiveEngine
A module that emits radiation based on the throttle of the engine.
* **AbsorberID**: a string specifying the SinkID of the RadioactiveSink to use

### RadioactiveResource
A module that emits radiation based on the amount of a resource present on a part

# Other

### RadiationShadowShield

### RadiationParameters