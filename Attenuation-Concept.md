A link is computed between a radiation source and a radiation sink via geometric ray casting methods.

The ray is divided into zones with different compositions. In practice these are either Empty, Parts or Terrain.

The algorithm marches along the zones from source and attenuates as it goes to create a final radiation flux value at a source from a given sink. The final dose rate at a sink is computed by summing the dose rates for all links contributing to a source 

## Case 1: Empty Space

Attenuation is done via the inverse square law. 

If = I0 * (d1^2)/(d2^2)

* I0 = dose at beginning of zone
* If = dose at end of zone
* d1 = distance from source at beginning of zone
* d2 = distance from source at end of zone

## Case 2: Part

Attenuation is done via the inverse square law and material attenuation

If = I0 * (d1^2)/(d2^2) * e^(-rho*lambda*(d2-d1))

* I0 = dose at beginning of zone
* If = dose at end of zone
* d1 = distance from source at beginning of zone
* d2 = distance from source at end of zone
rho = part density
lambda = gamma ray mass attenuation constant

## Case 3: Terrain

In the current model, all terrain is opaque no matter the thickness or composition. The attenuated value through a Terrain zone is always 0.0;

If = I0* 0.0

* I0 = dose at beginning of zone
* If = dose at end of zone

