# Bayesian Network Nodes
Covariates (Nodes) for inference on and prediction of EI (hidden tier) come from four different sources. The first block of covariates are produced by interpolating INFyS in situ measurements (instrumental tier). The second block are simply MODIS products distributed by NASA (instrumental tier). The third are based on MAD-Mex land cover classification maps (preconditions). The fourth are Holdridge life zones and a digital elevation model (contextual tier).

All variables (maps) mantain the same metadata: 

|Data|value|
|---|---|
|Geoid| WGS 84| 
|Datum| WGS_1984| 
|Spheroid|WGS84, 6378137, 298.257223563| 
|Projection|Lambert_Conformal_Conic_2SP|
|Extent|850000, 250000: 4150000, 2410000|

**INFyS based maps:** 

Mexican National Forestry and Soil Inventory (INFyS) measurements take place in cycles consisting in the sampling of over 22,000 plots over a period of 5 years. These plots are located on a regular grid with a spacing of 5 km, although certain types of locations can have a farther spacing; for example plots on arid and semi-arid communities have a distance of 20 km between them. INFyS includes the recollection of 152 variables on each plot. 39 of these are at a tree level; for example tree height, tree condition (alive, dead but standing or stump) and presence of insect plagues (descortezadores, defoliadores, barrenadores), etc.

Seventeen continuous variables were interpolated to produce wall-to-wall maps. Tree level variables were aggregated at plot level using different functions to generate training data (e.g. mean, media, standard deviation and absolute deviation of tree height per plot). These training points were associated to several covariates which are available wall-to-wall over Mexico. The first batch of covariates are remote sensing based, derived from MODIS Terra 16-day Vegetation Indices at 1 km resolution (MOD1342) and MODIS 16-day Nadir BRDF-Adjusted Reflectance at 1 km resolution (MCD43B4). For each of the layers of these MODIS products composites were based on different functions pixelwise applied to the image time series: mean, standard deviation, coefficient of variation, median, P20, P35, P65, P80, P95 and the same for dry and wet seasons (grouping by months: January, Febuary, March, April and December and by the remaining months respectively). In the case of the MOD1342 product only pixels with good (=0) and marginal (=1) reliability were processed. Finally there is an overlap in the layers included in the MOD1342 and MCD43B4 products so only reflectance bands 4,5 and 6 of MCD43B4 were included in the model building process. The second batch of covariates are climatic and topographic in nature: maximum, minimum and total precipitation monthly surfaces based on data comprising the period 1910-2009 which were resampled to 1 km using the nearest neighbor method as they originally have an 30 arc resolution. A Digital Elevation Model was also introduced to form a total of 281 covariates which entered each predictive model building exercise. It should be noted that for each remote sensing composite, a period of three years centered on the year of interest was used. For example, for the maps corresponding to the year 2004, composites include data from the years 2003 and 2005 as well. Random Forest Regression models (1000 trees) were trained on these data sets yielding the following accuracies:

|<sub>Variable|<sub>correlation (o-e)|<sub>rootMSE (o-e)|<sub>averageAbsError (o-e)|
|------|---------:|------:|-------:|----:|
|<sub>[AlturaTotal_media]|<sub>**0.835**|<sub>2.079|<sub>1.401|
|<sub>AlturaTotal_mediana|<sub>**0.811**|<sub>2.186|<sub>1.421|
|<sub>AlturaFusteLimpio_media|<sub>**0.788**|<sub>1.306|<sub>0.820|
|<sub>AlturaFusteLimpio_mediana|<sub>**0.757**|<sub>1.362|<sub>0.811|
|<sub>DiametroCopa_media|<sub>**0.743**|<sub>1.133|<sub>0.805|
|<sub>AlturaTotal_desvest|<sub>**0.737**|<sub>1.259|<sub>0.841|
|<sub>DiametroNormal_media|<sub>**0.734**|<sub>5.361|<sub>3.397|
|<sub>AlturaFusteLimpio_desvest|<sub>**0.729**|<sub>0.881|<sub>0.569|
|<sub>AlturaTotal_desvabs|<sub>**0.727**|<sub>1.033|<sub>0.682|
|<sub>ntree_fixed|<sub>**0.725**|<sub>273.335|<sub>198.676|
|<sub>AlturaFusteLimpio_desvabs|<sub>**0.717**|<sub>0.722|<sub>0.457|
|<sub>DiametroCopa_mediana|<sub>**0.709**|<sub>1.166|<sub>0.813|
|<sub>DiametroNormal_desvest|<sub>**0.689**|<sub>3.444|<sub>2.384|
|<sub>DiametroNormal_desvabs|<sub>**0.681**|<sub>2.731|<sub>1.873|
|<sub>DiametroNormal_mediana|<sub>**0.666**|<sub>5.606|<sub>3.437|
|<sub>DiametroCopa_desvabs|<sub>**0.657**|<sub>0.488|<sub>0.347|
|<sub>DiametroCopa_desvest|<sub>**0.656**|<sub>0.625|<sub>0.443|


_Average tree height 2004_
![Average tree height 2004](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/average_tree_height_2004.png)


As mentioned, categorical variables are also sampled at INFyS plots. Three of these were chosen to produce wall-to-wall maps over Mexico. The covariates for the models are the same as those used in the regression case but all models are now binary classifiers. For example, to produce probability of standing dead trees maps every plot with at least one count of a standing dead tree was labeled presence of standing dead trees, absence otherwise. To produce probability of insects on trees maps, a plot with at least one tree with insects was labeled presence of insects, absence otherwise and so on and so forth. From here, Random Forest classifiers were trained with the peculiarity of being grown on balanced trees. For each tree of the forest, it's bootstrap sample is balanced, meaning there is the same amount of "class 1" as there is of "class 0" (70% of the size of the smallest class). Final models consist of RFCs with 1000 trees. Usually, individual tree predictions are aggregated by means of a majority vote; however, instead of producing a hard classification by means of votes, the proportion of votes for the class “presence” was used to generate probability of presence maps. Taking a majority vote (classification threshold = 50%) classification accuracies are as follows:

|<sub>Variable|<sub>Overall classification error (o-e)|
|------|---------:|------:|-------:|----:|
|<sub>Probability of insects on trees|<sub>**0.74**|
|<sub>Probability standing dead trees|<sub>**0.73**|
|<sub>Probability de litter|<sub>**0.75**|


_Probability of litter 2004_
![Probability of litter 2004](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/probability_of_litter_2004.png)


**Modis product MOD17A2 composites**

The Terra/MODIS Gross Primary Productivity (GPP) product (MOD17A2) is a cumulative composite of GPP values based on the radiation-use efficiency concept that is potentially used as inputs to data models to calculate terrestrial energy, carbon, water cycle processes, and biogeochemistry of vegetation.  MOD17A2 is an 8-day composite at 1-km spatial resolution delivered as a gridded level-4 product.

It consists of three science data sets:

|<sub>HDF Layers|<sub>Unites |<sub>BIT Type|
|------|---------:|------:|
|<sub>Gpp_1km: Gross Primary Production|<sub>kg_C/m2|<sub>16-bit signed integer|
|<sub>PsnNet_1km: Net Photosynthesis (GPP – maintenance respiration)|<sub>kg_C/m2|<sub>16-bit signed integer|
|<sub>PSN_QC_1km: QC for GPP/PSN|<sub>Bit|<sub>8-bit unsigned integer|

In the same manner as remote sensing covariates for INFyS maps were produced, composites based on pixel-wise means and standard deviations were generated for periods of three years (year of interest +- 1 year). Full years, wet and dry seasons.

Filtered QC bits bad quality values: -1,2,3,255.

_Average GPP 2004_

![Average GPP 2004](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/average_gpp_2004.png)

**MAD-Mex land cover based variables**

Medium resolution (30m) MAD-Mex land cover classification maps were used to generate coarse resolution proportion of cover maps at 1km. First the original MAD-Mex scheme was aggregated to IPCC classes, with the difference that forest and shrubland was separated. Then these 30m resolution classification maps were overlayed on a 1km grid and the proportion of each class contained in each 1km pixel was calculated thus generating an additional continuous map at 1km spatial resolution for each class.

_Proportion (%) of agriculture per pixel, MAD-Mex 2003_


![Proportion of agriculture 2003](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/agriculture_madmex_2003.png)


**Context variables**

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