# Variables available
We are using variables derived from ground measurements (INFyS) and from remote sensors (MODIS). We did post processing of INFyS data to produce wall to wall coverage of continental Mexico at a resolution of 1 square km.  MODIS products were processed to match this resolution and the extent and projection required to produce a congruent dataset of homogeneous geographical coverage which we are sharing in dropbox.

**Projections data**

|Data|value|
|---|---|
|Geoid| WGS 84| 
|Datum| WGS_1984| 
|Spheroid|WGS84, 6378137, 298.257223563| 
|Projection|Lambert_Conformal_Conic_2SP|

**Extent????**

In the following sections we detail the specifics of each INFyS variable and then we present a summary of the general quality of our wall to wall products.

## AlturaTotal_media
## AlturaTotal_mediana
## AlturaFusteLimpio_media
## AlturaFusteLimpio_mediana
## DiametroCopa_media
## AlturaTotal_desvest
## DiametroNormal_media
## AlturaFusteLimpio_desvest
## AlturaTotal_desvabs
## ntree_fixed
## AlturaFusteLimpio_desvabs
## DiametroCopa_mediana
## DiametroNormal_desvest
## DiametroNormal_desvabs
## DiametroNormal_mediana
## DiametroCopa_desvabs
## DiametroCopa_desvest

# Quality

|Variable|correlation (o-e)|rootMSE (o-e)|averageAbsError (o-e)|mean_of_variable|
|-------|-----------------:|----------------:|------------------------:|----------------:|
|AlturaTotal_media|**0.835**|2.079|1.401|6.958|
|AlturaTotal_mediana|**0.811**|2.186|1.421|6.699|
|AlturaFusteLimpio_media|**0.788**|1.306|0.820|2.957|
|AlturaFusteLimpio_mediana|**0.757**|1.362|0.811|2.712|
|DiametroCopa_media|**0.743**|1.133|0.805|3.231|
|AlturaTotal_desvest|**0.737**|1.259|0.841|2.435|
|DiametroNormal_media|**0.734**|5.361|3.397|15.049|
|AlturaFusteLimpio_desvest|**0.729**|0.881|0.569|1.605|
|AlturaTotal_desvabs|**0.727**|1.033|0.682|1.871|
|ntree_fixed|**0.725**|273.335|198.676|444.336|
|AlturaFusteLimpio_desvabs|**0.717**|0.722|0.457|1.238|
|DiametroCopa_mediana|**0.709**|1.166|0.813|3.007|
|DiametroNormal_desvest|**0.689**|3.444|2.384|7.103|
|DiametroNormal_desvabs|**0.681**|2.731|1.873|5.295|
|DiametroNormal_mediana|**0.666**|5.606|3.437|13.207|
|DiametroCopa_desvabs|**0.657**|0.488|0.347|1.017|
|DiametroCopa_desvest|**0.656**|0.625|0.443|1.344|