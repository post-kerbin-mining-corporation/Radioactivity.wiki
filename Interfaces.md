You can add new Emitter or Absorber types by creating new PartModules that implement IRadiationAbsorber and IRadiationEmitter. They are described here:

# IRadiationAbsorber
Implement this if you want a custom absorber to do something with the radiation that is hit
* _GetSinkName_: gets the name of the RadioactiveSink that this absorber is associated with
* _GetAlias_: gets the UI alias of this sink
* _GetDetails_ : UI method, gets a Dictionary<string, string> describing the state of the absorber in a parameter, value format. For example, a crew container returns ["Shielding","5%"],["Dose to Crew", "XX Sv/s"].
* _AddRadiation_ : called once per physics frame by the associated RadioactiveSink to add the current radiation flux in Sv/s

#IRadiationEmitter
Implement this if you want a custom absorber to do something with the radiation that is hit
* _GetSourceName_: gets the name of the RadioactiveSource that this absorber is associated with
* _GetAlias_: gets the UI alias of this source
* _GetDetails_ : UI method, gets a Dictionary<string, string> describing the state of the emitter in a parameter, value format. For example, an engine returns ["Engine Emission","10kSv/s"].
* _IsEmitting_ : return true if there is any emission occurring
* _GetEmission_ : called once per physics frame by the associated RadioactiveSource. Should return the dose rate at the surface of the emitter in Sv/s

