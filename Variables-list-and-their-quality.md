# Bayesian Network Nodes
Covariates (Nodes) for inference on and prediction of EI come from four different sources. The first block of covariates are produced by interpolating INFyS in situ measurements. The second block are simply MODIS products distributed by NASA. The third are based on MAD-Mex land cover classification maps. The third are based on topographic data distributed by INEGI.  

All variables (maps) mantain the same metadata: 

|Data|value|
|---|---|
|Geoid| WGS 84| 
|Datum| WGS_1984| 
|Spheroid|WGS84, 6378137, 298.257223563| 
|Projection|Lambert_Conformal_Conic_2SP|
|Extent|850000, 250000: 4150000, 2410000|

**INFyS based maps: **
**Projections data**



# Hidden variable

## zz_delt_vp

# Context variables

## Holdridge life zones

### zvh_31

|id|Holdridge life zones|
|---|:---:|
|1|Desierto alvar [Templado - Lluvioso]|
|2|Desierto alvar [Templado - Muy Lluvioso]|
|3|Desierto alvar [Cálido - Muy Lluvioso]|
|4|Desierto Templado Cálido [Templado - Seco]|
|5|Desierto Subtropical [Cálido - Seco]|
|6|Tundra Húmeda subalpina [Templado - Lluvioso]|
|7|Tundra Húmeda alpina [Templado - Subhúmedo]|
|8|Estepa Espinosa prermontana [Templado - Seco]|
|9|Estepa montana [Templado - Seco]|
|10|Matorral Desértico [Cálido - Seco]|
|11|Matorral Desértico premontano [Cálido - Seco]|
|12|Matorral Desértico montano bajo [Templado - Seco]|
|13|Bosque Espinoso [Cálido - Seco]|
|14|Bosque Muy Seco [Cálido - Subhúmedo]|
|15|Bosque Seco premontano [Cálido - Subhúmedo]|
|16|Bosque Seco montano bajo [Templado - Subhúmedo]|
|17|Bosque Subhúmedo [Cálido - Lluvioso]|
|18|Bosque Subhúmedo premontano [Cálido - Lluvioso]|
|19|Bosque Subhúmedo montano [Templado - Subhúmedo]|
|20|Bosque Subhúmedo subalpino [Templado - Seco]|
|21|Bosque Subhúmedo subalpino [Templado - Subhúmedo]|
|22|Bosque Húmedo premontano [Cálido - Lluvioso]|
|23|Bosque Húmedo montano bajo [Templado - Lluvioso]|
|24|Bosque Húmedo montano [Templado - Lluvioso]|
|25|Bosque Húmedo subalpino [Templado - Lluvioso]|
|26|Bosque Lluvioso [Cálido - Muy Lluvioso]|
|27|Bosque Lluvioso premontano [Cálido - Muy Lluvioso]|
|28|Bosque Lluvioso montano bajo [Cálido - Muy Lluvioso]|
|29|Bosque Lluvioso montano bajo [Templado - Muy Lluvioso]|
|30|Bosque Lluvioso montano [Cálido - Muy Lluvioso]|
|31|Bosque Lluvioso montano [Templado - Muy Lluvioso]|



# Instrumental variables

In this sections we detail the specifics of each INFyS variable.  All of them were sampled in conglomerates of the national inventory grid. To produce a map of these variables over Mexican territory we did an extrapolation modelling using random forests and cubist....   In the table we present a summary of the general quality of our wall to wall products  **TODO: JULS**  

 
## Quality

|<sub>Variable|<sub>correlation (o-e)|<sub>rootMSE (o-e)|<sub>averageAbsError (o-e)|<sub>mean_of_variable|
|------|---------:|------:|-------:|----:|
|<sub>[AlturaTotal_media](#alturatotal_media)|<sub>**0.835**|<sub>2.079|<sub>1.401|<sub>6.958|
|<sub>AlturaTotal_mediana|<sub>**0.811**|<sub>2.186|<sub>1.421|<sub>6.699|
|<sub>AlturaFusteLimpio_media|<sub>**0.788**|<sub>1.306|<sub>0.820|<sub>2.957|
|<sub>AlturaFusteLimpio_mediana|<sub>**0.757**|<sub>1.362|<sub>0.811|<sub>2.712|
|<sub>DiametroCopa_media|<sub>**0.743**|<sub>1.133|<sub>0.805|<sub>3.231|
|<sub>AlturaTotal_desvest|<sub>**0.737**|<sub>1.259|<sub>0.841|<sub>2.435|
|<sub>DiametroNormal_media|<sub>**0.734**|<sub>5.361|<sub>3.397|<sub>15.049|
|<sub>AlturaFusteLimpio_desvest|<sub>**0.729**|<sub>0.881|<sub>0.569|<sub>1.605|
|<sub>AlturaTotal_desvabs|<sub>**0.727**|<sub>1.033|<sub>0.682|<sub>1.871|
|<sub>ntree_fixed|<sub>**0.725**|<sub>273.335|<sub>198.676|<sub>444.336|
|<sub>AlturaFusteLimpio_desvabs|<sub>**0.717**|<sub>0.722|<sub>0.457|<sub>1.238|
|<sub>DiametroCopa_mediana|<sub>**0.709**|<sub>1.166|<sub>0.813|<sub>3.007|
|<sub>DiametroNormal_desvest|<sub>**0.689**|<sub>3.444|<sub>2.384|<sub>7.103|
|<sub>DiametroNormal_desvabs|<sub>**0.681**|<sub>2.731|<sub>1.873|<sub>5.295|
|<sub>DiametroNormal_mediana|<sub>**0.666**|<sub>5.606|<sub>3.437|<sub>13.207|
|<sub>DiametroCopa_desvabs|<sub>**0.657**|<sub>0.488|<sub>0.347|<sub>1.017|
|<sub>DiametroCopa_desvest|<sub>**0.656**|<sub>0.625|<sub>0.443|<sub>1.344|


## Variable names

### AlturaTotal_media

### AlturaTotal_mediana

### AlturaFusteLimpio_media

### AlturaFusteLimpio_mediana

### DiametroCopa_media

### AlturaTotal_desvest

### DiametroNormal_media

### AlturaFusteLimpio_desvest

### AlturaTotal_desvabs

### ntree_fixed

### AlturaFusteLimpio_desvabs

### DiametroCopa_mediana

### DiametroNormal_desvest

### DiametroNormal_desvabs

### DiametroNormal_mediana

### DiametroCopa_desvabs

### DiametroCopa_desvest