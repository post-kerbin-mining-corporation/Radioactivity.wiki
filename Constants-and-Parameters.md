Settings for parts in the mod do need to be chosen somewhat carefully. Here are how some of the ones in the mod are done.

# Attenuation Constants
Attenuation constants are derived from material constants for 500 keV gamma rays. It's easier to find attenuation constants in linear terms (cm-1) so they should be converted via this formula. 

mass coefficient (cm2/g) = linear coefficient (cm-1) /density (g/cm3)
 
Additionally, input into the Radioactivity cfgs is specified in KSP standard units, so the mass attenuation constant in cm2/g must be converted to m2/t. 

cfg coefficient (m2/t) = mass attenuation coefficient (cm2/g)* 100

This has been done in the table below for some common materials you might find in spacecraft

|Material|Linear Attenuation Constant (cm-1)|Density (g/cm3)|Mass attenuation constant (cm2/g)|cfg attenuation constant|
|---|---|---|---|---|
|Aluminum| 0.227 |2.7| 0.085|8.5|
|Carbon Fiber| 0.196|1.6| 0.1225|12.2|
|Lead|1.64|11.36|0.1443|14.4|
|Water| 0.097|1.0|0.097|9.7|
|Iron| 0.196|7.87|0.0249|2.4|

Remember that these are multiplied by the total mass in the path for attenuation.

# Setting Emitters Strengths

Emitters are specified as dose rates in Sv/s at a distance of 0.5m from the source. For an unshielded nuclear reactor, a first approximation is given by:

dose rate (Sv/s) = 0.5 * thermal power rating (kW) / r (m)^2

Where r is 0.5 and thermal power rating is the heat output by the reactor. As an example for the LV-N, the reactor thermal output can be assumed to be the same as the power output of the engine (in reality it should be scaled by the efficiency of the nozzle):

thermal power (kW) = (thrust (kN) * Isp (s) * 9.81 m/s2) / 2

For the LV-N, this value is approximately 235,000 kW. Therefore the dose rate at 0.5m should be 470,000 Sv/s. Nasty. 