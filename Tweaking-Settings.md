Radioactivity is pretty customizable. It's possible to use ModuleManager to edit the settings contained in RadioactivitySettings.cfg quite easily. These fields are described here. 

## Raycaster Settings

* **RaycastDistance:** float, maximum distance to raycast for point radiation
* **FluxCutoff:** float, minimum flux level to propagate along attenuation paths
* **RaycastFluxStart:** float, starting default flux when propagating along paths (changing this can have consequences)
* **RaycastPositionDelta:** float, how much the geometry between two radiation link endpoints can change before we need to recalculate it
* **RaycastMassDelta:** float, how much the mass through a raypath can change before we need to recalculate it

## Part Defaults

* **DefaultMassAttenuationCoefficient:** float, default value for the mass attenuation coefficient for parts, in cm2/g
* **DefaultDensity:** float, default fallback for part density when procedural calculations fail

## Overlay Settings

* **OverlayRayLayer:**  int, layer on which
* **OverlayRayWidthMultiplier:** float, scaling for the width of the drawn rays
* **OverlayRayMinimumWidth:** float, min width of the drawn rays
* **OverlayRayMaximumWidth:** float, max width of the drawn rays
* **OverlayRayMaterial:** string, shader address

## Kerbal Effect Settings

* **EnableKerbalEffects:** bool, enable effects on kerbals
* **EnableKerbalDeath:** bool, enable permadeath of kerbals instead of MIA-ness
* **RadiationSicknessThreshold:** float, threshold before inducing radiation sickness (Sv)
* **RadiationDeathThreshold:** float, threshold for lifetime exposure before inducing death (Sv)
* **RadiationHealThreshold:** float, threshold for current exposure before on-mission healing (SV/s)
* **RadiationHealRate:** double, rate at which radiation exposure "heals" when on a mission (Sv/s). Default is about 0.1 Sv/yr (human)
* **RadiationHealRateKSC:** double, rate at which radiation exposure "heals" at the KSC (Sv/s). Default is about 5 Sv/yr (human)

## Non-kerbal Effect Settings

* **EnableScienceEffects:** bool, enable degradation of science returns
* **EnableProbeEffects:** bool, enable degradation of probe cores under long radiation exposure

## Simulation Toggles

* **EnablePointRadiation:**, bool, enable simulation of point radiation
* **EnableSolarRadiation:** bool, unused
* **EnableCosmicRadiation:** bool, unused

## Debugging

* **DebugUI:** bool, if on, generates UI debug messages
* **DebugOverlay:** bool, if on, debug overlays
* **DebugSourceSinks:** bool, if on, generates debug messages for Source and Sink objects
* **DebugModules:** bool, if on, debug modules added by Radioactivity
* **DebugNetwork:** bool, if on, generates network creation/destruction/modification messages
* **DebugRaycasting:** bool, if on, generates debug messages when building raycast paths
