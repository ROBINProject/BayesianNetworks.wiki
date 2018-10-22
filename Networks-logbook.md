### Semi-naive exploratory arrangement
We did an initial exploration setting-up networks with a naive arrangement under [zz_delt_vp](Variables-list-and-their-quality#zz_delt_vp). It was further conditioned by a variation of holdridge life zones as well as data of the digital elevation model ([dem30_mean1000](dem30_mean1000) & [dem30_sd1000](#dem30_sd1000)). The general graph of these BNs is shown in the following figure.

![Generic semi-naive BN arrangement 3T-EI](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/generic_BN.png)


We did this training with the Python module called [_IE_trainer_Interface_win_](https://github.com/ROBINProject/BayesianNetworks/blob/master/Scripts/Netica_API/Python/Automation_COM/IE_trainer_Interface_win.pyw). A summary of error rates of these preliminary analyses follows.

|<sub>Context conditioner of Naive BN|<sub> 2 stages|<sub> 3 stages|<sub> 4 stages|<sub> 5 stages|<sub> 10 stages|
|---|---|---|---|---|---|
|<sub>Zvh_8ph|<sub> 0.602|<sub> 0.558|<sub> 0.520|<sub> 0.489|<sub> 0.383|
|<sub>zvh|<sub> 0.575|<sub> 0.526|<sub> 0.481|<sub> 0.445|<sub> 0.329|
|<sub>zvh_31|<sub> 0.549|<sub> 0.489|<sub> 0.442|<sub> 0.403|<sub> 0.286|

Following this preliminary analysis we selected the combination of conditioning by [zvh_31](Variables-list-and-their-quality#zvh_31) and node discretized into 10 levels. We did an exercise fitting a BN without preconditioning of the "hidden" node [zz_delt_vp](Variables-list-and-their-quality#zz_delt_vp).  The rest of the BN tested were built with a conditioning of [zz_delt_vp](Variables-list-and-their-quality#zz_delt_vp) by a set of variables describing the known land cover proportions in the pixel.  With this basic setting we conducted a step-wise search of a BN minimizing the total error rate using a scoring learning algorithm.  The resulting node selection was then used in further exploration we did manually.  These new networks were explored by training with the scoring algorithm, and once a satisfactory configuration was achieved, we trained that BN with the EM algorithm eliminating the previous estimates of CPT. In all cases the EM algorithm produced a fair reduction in the overall error rate of the BN. All maps illustrating Ecosystem Integrity below are in the range 0 (red) to 100 (green).

#### Network without preconditioning

##### EI_Naive_Step_n5_zvh31_peinada_sin_medias_oct2_EMBB - copia

![EI_Naive_Step_n5_zvh31_peinada_sin_medias_oct2_EMBB - copia](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/EI_Naive_Step_n5_zvh31_peinada_sin_medias_oct2_EMBB%20-%20copia.png)

```javascript 
{"EI_Naive_Step_n5_zvh31_peinada_sin_medias_oct2_EMBB - copia":{
"Description": "Ecosystem integrity in a tree augmented network. Instrumental nodes discretized to 5 states.Both dem30_sd1000 and latitude were linked to each one of the nodes.Proporciones of asentamiento, bosques, matorrales, agricultura, and pastizal were not included",
"Training_data_set": "bn_train_20150830_sin_NA_Boosted.csv",
"Results": [
    {"Absolute error (rms)": "1.706"},
    {"Error rate (%)": "13.62"},
    {"Logarithmic loss": "0.3343"},
    {"Quadratic loss": "0.188"},
    {"Spherical payoff": "0.8901"}
      ],
"Variables (variance reduction)": [
    {"ntree_fixed": "0.08216"},
    {"PsnNet_1km_std": "0.09541"},
    {"PsnNet_1km_wetmean": "0.05674"},
    {"DiametroNormal_desvabs": "0.09741"},
    {"Gpp_1km_mean": "0.0447"},
    {"PsnNet_1km_mean": "0.006137"},
    {"zz_delt_vp": "15.34"},
    {"PsnNet_1km_wetstd": "0.08113"},
    {"prob_plaga": "0.008015"},
    {"Gpp_1km_wetstd": "0.1042"},
    {"latitude": "0"},
    {"dem30_sd1000": "0"},
    {"AlturaFusteLimpio_median": "0.1113"},
    {"PsnNet_1km_drystd": "0.07842"},
    {"DiametroNormal_desvest": "0.08044"},
    {"AlturaFusteLimpio_desvab": "0.1591"},
    {"zvh_31": "0"},
    {"prob_arip_pie": "0.1837"},
    {"AlturaTotal_desvest": "0.1183"},
    {"Insectos": "0.009728"},
    {"PsnNet_1km_drymean": "0.04817"},
    {"prob_hojarasca": "0.2037"},
    {"DiametroCopa_mediana": "0.02889"},
    {"DiametroCopa_desvest": "0.05384"}
      ]
 }
}
```



#### Preconditioned by natural vegetation coverage


##### EI_Naive_Step_n10_zvh31_peinada_sin_medias_oct4

![BN_EI_Naive_Step_n10_zvh31_peinada_sin_medias_oct4](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/BN_EI_Naive_Step_n10_zvh31_peinada_sin_medias_oct4.png)

![EI_Naive_Step_n10_zvh31_peinada_sin_medias_oct4](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/EI_Naive_Step_n10_zvh31_peinada_sin_medias_oct4.png)

```javascript 
{"EI_Naive_Step_n10_zvh31_peinada_sin_medias_oct4":{
"Description: TAN modified",
"Nodes": "Discretized to 10 states",
"Context conditions": "zvh_31, the standard deviation of elevation and latitude. Latitude was linked to zvh_31. Some links from zvh_31 and dem30_sd1000 to instrumental nodes were deleted.",
"Training_data_set": "bn_train_20150830_sin_NA_Boosted.csv",
"Results": [
    {"Absolute error (rms)": "2.132"},
    {"Error rate (%)": "23.54"},
    {"Logarithmic loss": "0.578"},
    {"Quadratic loss": "0.3158"},
    {"Spherical payoff": "0.812"}
      ],
"Variables (variance reduction)": [
    {"ntree_fixed": "0.3138"},
    {"PsnNet_1km_std": "0.4423"},
    {"DiametroNormal_desvabs": "0.4608"},
    {"Gpp_1km_mean": "0.1114"},
    {"PsnNet_1km_mean": "0.04424"},
    {"zz_delt_vp": "36.83"},
    {"proporcion_pastizal": "3.787"},
    {"PsnNet_1km_wetstd": "0.3057"},
    {"zvh_31": "0"},
    {"proporcion_agricultura": "2.992"},
    {"Gpp_1km_wetstd": "2.765"},
    {"latitude": "0"},
    {"dem30_sd1000": "0"},
    {"AlturaFusteLimpio_median": "6.493"},
    {"PsnNet_1km_drystd": "0.02311"},
    {"DiametroNormal_desvest": "0.3264"},
    {"AlturaFusteLimpio_desvab": "0.5506"},
    {"proporcion_matorrales": "1.506"},
    {"proporcion_asentamientos": "0.2565"},
    {"prob_arip_pie": "0.005222"},
    {"AlturaTotal_desvest": "0.9335"},
    {"Insectos": "0.001612"},
    {"PsnNet_1km_drymean": "0.1749"},
    {"prob_hojarasca": "2.389"},
    {"DiametroCopa_mediana": "0.06295"},
    {"proporcion_bosques": "1.841"},
    {"DiametroCopa_desvest": "0.118"}
      ]
 }
}
```




##### EI_TAN_zvh31_con_medias_EM - boosted_2

![EI_TAN_zvh31_con_medias_EM - boosted_2](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/EI_TAN_zvh31_con_medias_EM%20-%20boosted_2.png)

```javascript 
{"EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": 
"Structure: TAN modified."  
"Nodes: discretized to 10 states."  
"Context conditions: Holdridge Live Zones with 31 classes, Mean and standard deviation of elevation"  
"In case of chains of nodes, only the context's nodes were linked to the first nodes in the chain"  
"Some nodes were deleted"  
"Training_data_set": "bn_train_20150830_sin_NA_Boosted.csv",
"Results": [
    {"Absolute error (rms)": "2.69"},
    {"Error rate (%)": "40.26"},
    {"Logarithmic loss": "1.01"},
    {"Quadratic loss": "0.5216"},
    {"Spherical payoff": "0.6765"}
      ],
"Variables (variance reduction)": [
    {"ntree_fixed": "0.005549"},
    {"PsnNet_1km_std": "0.01003"},
    {"DiametroNormal_desvabs": "0.01503"},
    {"zvh_31": "0"},
    {"Gpp_1km_mean": "0.001643"},
    {"PsnNet_1km_mean": "0.004567"},
    {"zz_delt_vp": "17.34"},
    {"proporcion_pastizal": "0.2473"},
    {"PsnNet_1km_wetstd": "0.005988"},
    {"prob_plaga": "0.00022"},
    {"proporcion_agricultura": "0.2591"},
    {"Gpp_1km_wetstd": "0.04696"},
    {"dem30_sd1000": "0"},
    {"PsnNet_1km_drystd": "0.002818"},
    {"DiametroCopa_media": "0.009003"},
    {"dem30_mean1000": "0"},
    {"DiametroNormal_desvest": "0.01449"},
    {"AlturaFusteLimpio_desvab": "0.03901"},
    {"proporcion_matorrales": "0.001823"},
    {"proporcion_asentamientos": "0.286"},
    {"prob_arip_pie": "0.001373"},
    {"AlturaTotal_desvest": "0.0236"},
    {"PsnNet_1km_drymean": "0.01934"},
    {"prob_hojarasca": "0.02928"},
    {"AlturaFusteLimpio_media": "0.09584"},
    {"proporcion_bosques": "0.4654"},
    {"DiametroCopa_desvest": "0.01093"}
      ]
 }
}
```




##### EI_TAN_zvh31_con_medias_EM - boosted_1


![EI_TAN_zvh31_con_medias_EM - boosted_1]
(https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/EI_TAN_zvh31_con_medias_EM%20-%20boosted_1.png)

```javascript 
{"EI_TAN_zvh31_con_medias_EM - boosted_1":{
"Description":  
"Structure: TAN modified."  
"Nodes: discretized to 10 states."  
"Context conditions: Holdridge Live Zones with 31 classes, standard deviation of elevation."  
"In case of chains of nodes, some links were deleted"  
"Some nodes were deleted",    
"Training_data_set": "bn_train_20150830_sin_NA_Boosted.csv",
"Results": [
    {"Absolute error (rms)": "1.533"},
    {"Error rate (%)": "11.52"},
    {"Logarithmic loss": "0.2792"},
    {"Quadratic loss": "0.1604"},
    {"Spherical payoff": "0.907"}
      ],
"Variables (variance reduction)": [
    {"ntree_fixed": "0.2916"},
    {"PsnNet_1km_std": "0.2784"},
    {"DiametroCopa_media": "0.03732"},
    {"zvh_31": "0"},
    {"Gpp_1km_mean": "0.004017"},
    {"PsnNet_1km_mean": "0.01791"},
    {"zz_delt_vp": "36.02"},
    {"proporcion_pastizal": "3.1"},
    {"PsnNet_1km_wetstd": "0.1641"},
    {"prob_plaga": "0.0007766"},
    {"proporcion_agricultura": "2.571"},
    {"Gpp_1km_wetstd": "0.3482"},
    {"latitude": "0"},
    {"dem30_sd1000": "0"},
    {"PsnNet_1km_drystd": "0.003319"},
    {"DiametroNormal_desvabs": "0.4273"},
    {"DiametroNormal_desvest": "0.2288"},
    {"AlturaFusteLimpio_desvab": "0.651"},
    {"proporcion_matorrales": "1.124"},
    {"proporcion_asentamientos": "0.2826"},
    {"prob_arip_pie": "0.004758"},
    {"AlturaTotal_desvest": "0.754"},
    {"PsnNet_1km_drymean": "0.1225"},
    {"prob_hojarasca": "0.09662"},
    {"AlturaFusteLimpio_media": "0.8029"},
    {"proporcion_bosques": "1.263"},
    {"DiametroCopa_desvest": "0.0726"}
      ]
 }
}
```




##### EI_Naive_Step_n10_zvh31_boosted_oct3CdTAN

![EI_Naive_Step_n10_zvh31_boosted_oct3CdTAN](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/EI_Naive_Step_n10_zvh31_boosted_oct3CdTAN.png)

```javascript 
{"EI_Naive_Step_n10_zvh31_boosted_oct3CdTAN":{
"Description":  
"Structure: TAN modified."  
"Nodes: discretized to 5 states."  
"Context conditions: Holdridge Live Zones with 31 classes, Mean of elevation and latitude"  
"In case of chains of nodes, all the links were connected"  
"precondition nodes: (Proporciones of asentamiento, bosques, matorrales, agricultura, and pastizal"): present and linked to zz_delt_vp_1
"Some nodes were deleted",  
"Training_data_set": "bn_train_20150830_sin_NA_Boosted.csv",
"Results": [
    {"Absolute error (rms)": "2.248"},
    {"Error rate (%)": "27.91"},
    {"Logarithmic loss": "0.6745"},
    {"Quadratic loss": "0.369"},
    {"Spherical payoff": "0.7784"}
      ],
"Variables (variance reduction)": [
    {"AlturaTotal_media": "0.04867"},
    {"PsnNet_1km_drymean": "0.00852"},
    {"prob_hojarasca": "0.03322"},
    {"DiametroNormal_media": "0.05899"},
    {"ntree_fixed": "0.00569"},
    {"proporcion_pastizal": "0.6433"},
    {"PsnNet_1km_std": "0.02872"},
    {"Gpp_1km_wetmean": "0.02611"},
    {"DiametroCopa_media": "0.03607"},
    {"zvh_31": "0"},
    {"proporcion_bosques": "0.1694"},
    {"proporcion_agricultura": "0.571"},
    {"dem30_mean1000": "0"},
    {"Gpp_1km_wetstd": "0.02987"},
    {"latitude": "0"},
    {"proporcion_matorrales": "0.05331"},
    {"proporcion_asentamientos": "0.2571"},
    {"zz_delt_vp": "17.14"}
      ]
 }
}
```




##### EI_Naive_Step_n10_zvh31_boosted_oct3CeTAN

![EI_Naive_Step_n10_zvh31_boosted_oct3CeTAN]
(https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/EI_Naive_Step_n10_zvh31_boosted_oct3CeTAN.png)

```javascript 
{"EI_Naive_Step_n10_zvh31_boosted_oct3CeTAN":{
"Description": 
"Structure: TAN modified."  
"Nodes: discretized to 5 states."  
"Context conditions: Holdridge Live Zones with 31 classes, Mean of elevation and latitude"  
"In case of chains of nodes, all the links were connected"  
"precondition nodes: (Proporciones of asentamiento, bosques, matorrales, agricultura, and pastizal"): present and linked to zz_delt_vp_1"   
"Some nodes were deleted", I (Octavio) think this network is equal to EI_Naive_Step_n10_zvh31_boosted_oct3CdTAN-2",  
"Training_data_set": "bn_train_20150830_sin_NA_Boosted.csv",
"Results": [
    {"Absolute error (rms)": "2.25"},
    {"Error rate (%)": "28.06"},
    {"Logarithmic loss": "0.6761"},
    {"Quadratic loss": "0.3704"},
    {"Spherical payoff": "0.7774"}
      ],
"Variables (variance reduction)": [
    {"AlturaTotal_media": "0.03998"},
    {"PsnNet_1km_drymean": "0.01036"},
    {"prob_hojarasca": "0.03161"},
    {"zz_delt_vp": "21.24"},
    {"ntree_fixed": "0.02034"},
    {"proporcion_pastizal": "1.081"},
    {"PsnNet_1km_std": "0.0373"},
    {"Gpp_1km_wetmean": "0.04518"},
    {"zvh_31": "0"},
    {"DiametroCopa_media": "0.03715"},
    {"proporcion_bosques": "0.1754"},
    {"proporcion_agricultura": "0.9706"},
    {"dem30_mean1000": "0"},
    {"Gpp_1km_wetstd": "0.03301"},
    {"latitude": "0"},
    {"proporcion_matorrales": "0.213"},
    {"proporcion_asentamientos": "0.2621"},
    {"DiametroNormal_media": "0.06867"}
      ]
 }
}
```




##### EI_Naive_Step_n10_zvh31_boosted_oct3Ca

![EI_Naive_Step_n10_zvh31_boosted_oct3Ca](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/EI_Naive_Step_n10_zvh31_boosted_oct3Ca.png)

```javascript 
{"EI_Naive_Step_n10_zvh31_boosted_oct3Ca":{
"Description":  
"Structure: Naive"  
"Nodes: discretized to 10 states"  
"Context conditions given by Holdridge Live Zones with 31 classes, elevation and latitude. Medians used instead of means if available"  
"precondition nodes: (proporcion_asentamientos, proporcion_bosques, proporcion_matorrales, proporcion_agricultura and proporcion_pastizal) present and linked to zz_delt_vp_1".

"Training_data_set": "bn_train_20150830_sin_NA_Boosted.csv",
"Results": [
    {"Absolute error (rms)": "2.557"},
    {"Error rate (%)": "31.88"},
    {"Logarithmic loss": "0.9074"},
    {"Quadratic loss": "0.4432"},
    {"Spherical payoff": "0.7368"}
      ],
"Variables (variance reduction)": [
    {"AlturaTotal_desvest": "0.1107"},
    {"AlturaTotal_media": "0.07713"},
    {"PsnNet_1km_drymean": "0.0219"},
    {"prob_hojarasca": "0.03797"},
    {"zz_delt_vp": "22.99"},
    {"ntree_fixed": "0.1396"},
    {"proporcion_pastizal": "1.085"},
    {"PsnNet_1km_std": "0.05983"},
    {"DiametroCopa_media": "0.05707"},
    {"zvh_31": "0"},
    {"proporcion_bosques": "0.1454"},
    {"proporcion_agricultura": "0.9424"},
    {"dem30_mean1000": "0"},
    {"Gpp_1km_wetstd": "0.1045"},
    {"latitude": "0"},
    {"proporcion_matorrales": "0.2172"},
    {"proporcion_asentamientos": "0.2829"},
    {"DiametroNormal_media": "0.1315"}
      ]
 }
}
```




##### EI_Naive_Step_n10_zvh31_boosted_oct3Cb

![EI_Naive_Step_n10_zvh31_boosted_oct3Cb](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/EI_Naive_Step_n10_zvh31_boosted_oct3Cb.png)

```javascript 
{"EI_Naive_Step_n10_zvh31_boosted_oct3Cb":{
"Description": 
"Structure: Naive"   
"Nodes: discretized to 10 states"    
"Context conditions: Holdridge Live Zones with 31 classes Mean of elevation and latitude"  
"precondition nodes: (Proporciones of asentamiento, bosques, matorrales, agricultura, and pastizal): present and linked to zz_delt_vp_"  
"Some nodes were deleted."  
"Training_data_set": "bn_train_20150830_sin_NA_Boosted.csv",
"Results": [
    {"Absolute error (rms)": "2.609"},
    {"Error rate (%)": "34.58"},
    {"Logarithmic loss": "0.9325"},
    {"Quadratic loss": "0.4699"},
    {"Spherical payoff": "0.7171"}
      ],
"Variables (variance reduction)": [
    {"AlturaTotal_desvest": "0.07857"},
    {"AlturaTotal_media": "0.07427"},
    {"PsnNet_1km_drymean": "0.02153"},
    {"prob_hojarasca": "0.02995"},
    {"zz_delt_vp": "17.7"},
    {"ntree_fixed": "0.08485"},
    {"proporcion_pastizal": "0.617"},
    {"DiametroCopa_media": "0.03853"},
    {"zvh_31": "0"},
    {"proporcion_bosques": "0.1636"},
    {"proporcion_agricultura": "0.5924"},
    {"dem30_mean1000": "0"},
    {"Gpp_1km_wetstd": "0.07881"},
    {"latitude": "0"},
    {"proporcion_matorrales": "0.04829"},
    {"proporcion_asentamientos": "0.2412"}
      ]
 }
}
```




##### EI_TAN_zvh31_con_medias_EM_boo_1_sin_lat

![EI_TAN_zvh31_con_medias_EM_boo_1_sin_lat](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/EI_TAN_zvh31_con_medias_EM_boo_1_sin_lat.png)

```javascript 
{"EI_TAN_zvh31_con_medias_EM_boo_1_sin_lat":{
"Description":  
"Structure: TAN modified"   
"Nodes: discretized to 10 states"    
"Context conditions: Holdridge Live Zones with 31 classes and Mean of elevation"  
"In case of chains of nodes, some links were deleted"  
"precondition nodes: (Proporciones of asentamiento, bosques, matorrales, agricultura, and pastizal): present and linked to zz_delt_vp_"  
"Some nodes were deleted."  
"Training_data_set": "bn_train_20150830_sin_NA_Boosted.csv",
"Results": [
    {"Absolute error (rms)": "2.309"},
    {"Error rate (%)": "27.61"},
    {"Logarithmic loss": "0.6944"},
    {"Quadratic loss": "0.3734"},
    {"Spherical payoff": "0.7766"}
      ],
"Variables (variance reduction)": [
    {"ntree_fixed": "0.1289"},
    {"PsnNet_1km_std": "0.1014"},
    {"DiametroCopa_media": "0.03105"},
    {"zvh_31": "0"},
    {"Gpp_1km_mean": "0.002342"},
    {"PsnNet_1km_mean": "0.01403"},
    {"zz_delt_vp": "15.78"},
    {"proporcion_pastizal": "0.5806"},
    {"PsnNet_1km_wetstd": "0.03485"},
    {"prob_plaga": "0.001074"},
    {"proporcion_agricultura": "0.5488"},
    {"Gpp_1km_wetstd": "0.2266"},
    {"PsnNet_1km_drystd": "0.002881"},
    {"DiametroNormal_desvabs": "0.155"},
    {"dem30_mean1000": "0"},
    {"DiametroNormal_desvest": "0.1338"},
    {"AlturaFusteLimpio_desvab": "0.1463"},
    {"proporcion_matorrales": "0.03488"},
    {"proporcion_asentamientos": "0.1854"},
    {"prob_arip_pie": "0.001069"},
    {"AlturaTotal_desvest": "0.1462"},
    {"PsnNet_1km_drymean": "0.08729"},
    {"prob_hojarasca": "0.08417"},
    {"AlturaFusteLimpio_media": "0.2093"},
    {"proporcion_bosques": "0.1806"},
    {"DiametroCopa_desvest": "0.05381"}
      ]
 }
}
```




##### EI_Naive_Step_n10_zvh31_boosted_oct3CcTAN

![EI_Naive_Step_n10_zvh31_boosted_oct3CcTAN](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/EI_Naive_Step_n10_zvh31_boosted_oct3CcTAN.png)

```javascript 
{"EI_Naive_Step_n10_zvh31_boosted_oct3CcTAN":{
"Description": 
"Structure: TAN modified"  
"Nodes: discretized to 10 states"  
"Context conditions: Holdridge Live Zones with 31 classes, Mean of elevation and latitude"  
"In case of chains of nodes, all the links were connected"  
"precondition nodes: (Proporciones of asentamiento, bosques, matorrales, agricultura, and pastizal): present and linked to zz_delt_vp_"  
"Some nodes were deleted"  
"Training_data_set": "bn_train_20150830_sin_NA_Boosted.csv"  
"Results": [
    {"Absolute error (rms)": "1.515"},
    {"Error rate (%)": "11.78"},
    {"Logarithmic loss": "0.2824"},
    {"Quadratic loss": "0.1633"},
    {"Spherical payoff": "0.9056"}
      ],
"Variables (variance reduction)": [
    {"AlturaTotal_media": "0.08005"},
    {"PsnNet_1km_drymean": "0.01529"},
    {"prob_hojarasca": "0.0282"},
    {"DiametroNormal_media": "0.107"},
    {"ntree_fixed": "0.1046"},
    {"proporcion_pastizal": "0.7155"},
    {"PsnNet_1km_std": "0.04014"},
    {"Gpp_1km_wetmean": "0.03401"},
    {"DiametroCopa_media": "0.04328"},
    {"zvh_31": "0"},
    {"proporcion_bosques": "0.1463"},
    {"proporcion_agricultura": "0.6294"},
    {"dem30_mean1000": "0"},
    {"Gpp_1km_wetstd": "0.07682"},
    {"latitude": "0"},
    {"proporcion_matorrales": "0.06889"},
    {"proporcion_asentamientos": "0.2348"},
    {"zz_delt_vp": "17.38"}
      ]
 }
}
```