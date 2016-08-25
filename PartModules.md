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
* **UIName**: a string specifying a UI alias for this sink

### RadiationInstrument
A module that modifies the science return of science modules on the part based on radiation dose rate. 
* **AbsorberID**: a string specifying the SinkID of the RadioactiveSink to use
* **UIName**: a string specifying a UI alias for this sink
* **PenaltyCurve** : a FloatCurve with keys being dose rates and values being scaling values for experiments, e.g. key = 0 1.0 means no penalty at 0 Sv/s, and key = 2 0.05 means a penalty of 95% at 2 Sv/s

### RadiationDroneCore
A module that modifies the SAS level of a probe core based on radiation dose rate. 
* **AbsorberID**: a string specifying the SinkID of the RadioactiveSink to use
* **UIName**: a string specifying a UI alias for this sink
* **PenaltyCurve** : a FloatCurve with keys being dose rates and values being penalties to SAS level, e.g. key = 0 0 means no penalty at 0 Sv/s, and key = 2 3 means a penalty of 3 at 2 Sv/s

### RadiationShieldedCrewContainer
A module that irradiates crew members in the current part based on the radiation dose rate. Provides a scalar for shielding. 
* **AbsorberID**: a string specifying the SinkID of the RadioactiveSink to use
* **UIName**: a string specifying a UI alias for this sink
* **RadiationAttenuationFraction**: A float specifying the amount of radiation to attenuate from the surface value (0.0-1.0, where 1.0 is all)

# Sources

## RadioactiveSource

## Emitter Modules

### RadioactiveEngine
A module that emits radiation based on the throttle of the engine.
* **SourceID**: a string specifying the SourceID of the RadioactiveSource to use
* **UIName**: a string specifying a UI alias for this emitter in the UI
* **EngineID**: a string specifying the ModuleEnginesFX EngineID to use
* **EmissionAtMax**: a float specifying the dose of radiation at the surface of the part in Sv/s at max throttle

### RadioactiveResource
A module that emits radiation based on the amount of a resource present on a part
* **SourceID**: a string specifying the SourceID of the RadioactiveSource to use
* **UIName**: a string specifying a UI alias for this emitter in the UI
* **ResourceName**: a string specifying the name of the resource to be radioactive
* **EmissionPerUnit**: a float specifying the dose of radiation at the surface of the part in Sv/s

# Other

### RadiationShadowShield
Defines a shadow shield inside a part to virtually attenuate rays from a certain direction

* **ShieldName**: unused
* **ShieldGeometry**: unused
* **ShieldPosition**: a Vector3 string specifying relative position of the shield in part space
* **ShieldDensity**: a float specifying density of the shield
* **ShieldThickness**: a float specifying thickness of the shield
* **MassAttenuationCoeffecient**: a float defining the mass attenuation constant for the shield

### RadiationParameters
Provides the ability to override auto-calculated radiation-attenuating parameters for a part

* **Density**: a float overriding part density
* **AttenuationCoefficient**: a float overriding the mass attenuation constant