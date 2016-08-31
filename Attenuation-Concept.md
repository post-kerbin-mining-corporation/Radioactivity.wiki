A link is computed between a radiation source and a radiation sink via geometric ray casting methods.

The ray is divided into zones with different compositions. In practice these are either Empty, Parts or Terrain.

The algorithm marches along the zones from source and attenuates as it goes to create a final radiation flux value at a source from a given sink. The final dose rate at a sink is computed by summing the dose rates for all links contributing to a source 

## Case 1: Empty Space

Attenuation is done via the inverse square law. 

If = I0 * (d1^2)/(d2^2)

* I0 = dose rate at beginning of zone (Sv/s)
* If = dose rate at end of zone (Sv/s) 
* d1 = distance from source at beginning of zone (m)
* d2 = distance from source at end of zone (m)

## Case 2: Part

Attenuation is done via the inverse square law for distance multiplied by material attenuation.

If = I0 * (d1^2)/(d2^2) * e^(-rho * lambda * (d2-d1))

* I0 = dose rate at beginning of zone (Sv/s)
* If = dose rate at end of zone (Sv/s)
* d1 = distance from source at beginning of zone (m)
* d2 = distance from source at end of zone (m)
* rho = part density (t/m3)
* lambda = gamma ray mass attenuation constant (m2/t)

Rho is derived procedurally from part mass and part drag cubes. Lambda is set at 8.5 by default (approximately aluminum), it can be changed for any part using a provided PartModule.

## Case 3: Terrain

In the current model, all terrain is opaque no matter the thickness or composition. The attenuated value through a Terrain zone is always 0.0;

If = I0 * 0.0

* I0 = dose rate at beginning of zone (Sv/s)
* If = dose rate at end of zone (Sv/s)

