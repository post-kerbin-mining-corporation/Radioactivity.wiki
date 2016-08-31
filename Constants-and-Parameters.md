# Attenuation Constants
Attenuation constants are derived from material constants for 500 keV gamma rays. It's easier to find attenuation constants in linear terms (cm-1) so they should be converted via this formula. 

mass constant = linear constant/density (g/cm3)

Additionally, input into the Radioactivity cfgs is specified in KSP standard units, so the mass attenuation constant in cm2/g must be converted to m2/t. 

cfg constant = mass constant * 100

This has been done in the table below for some common materials you might find in spacecraft

|Material|Linear Attenuation Constant (cm-1)|Density (g/cm3)|Mass attenuation constant (cm2/g)|cfg attenuation constant|
|---|---|---|---|---|
|Aluminum| 0.227 |2.7| 0.085|8.5|
|Carbon Fiber| 0.196|1.6| 0.1225|12.2|
|Lead|1.64|11.36|0.1443|14.4|
|Water| 0.097|1.0|0.097|9.7|
|Iron| 0.196|7.87|0.0249|2.4|