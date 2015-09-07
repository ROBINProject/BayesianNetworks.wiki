### Semi-naive exploratory arrangement
We did an initial exploration setting-up networks with a naive arrangement under [zz_delta_vp](#zz_delta_vp). It was further conditioned by a variation of holdridge life zones as well as data of the digital elevation model ([dem30_mean1000](dem30_mean1000) & [dem30_sd1000](#dem30_sd1000)). The general graph of these BNs is shown in the following figure.

![Generic semi-naive BN arrangement](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/generic_BN.png)


We did this training with the Python module called [_IE_trainer_Interface_win_](https://github.com/ROBINProject/BayesianNetworks/blob/master/Scripts/Netica_API/Python/Automation_COM/IE_trainer_Interface_win.pyw). A summary of error rates of these preliminary analyses follows.

|<sub>Context conditioner of Naive BN|<sub> 2 stages|<sub> 3 stages|<sub> 4 stages|<sub> 5 stages|<sub> 10 stages|
|---|---|---|---|---|---|
|<sub>Zvh_8ph|<sub> 0.602|<sub> 0.558|<sub> 0.520|<sub> 0.489|<sub> 0.383|
|<sub>zvh|<sub> 0.575|<sub> 0.526|<sub> 0.481|<sub> 0.445|<sub> 0.329|
|<sub>zvh_31|<sub> 0.549|<sub> 0.489|<sub> 0.442|<sub> 0.403|<sub> 0.286|

Following this preliminary analysis we selected the combination of conditioning by [zvh_31](#zvh_31) and node discretized into 10 levels.  With this basic setting we conducted a step-wise search of a BN minimizing the total error rate using a scoring learning algorithm.  The resulting node selection was then used in further exploration we did manually.  These new networks were initially trained with the scoring algorithm, and once a satisfactory configuration was achieved, we trained that BN with the EM algorithm, which in all cases produced a fair reduction in the overall error rate of the BN.



##### EI_Naive_Step_n10_zvh31_boosted_oct3Ca

```javascript
{"EI_Naive_Step_n10_zvh31_boosted_oct3Ca":{
"Description": "Ecosystem integrity in a tree augmented network. Instrumental nodes discretized to 10 states. Entering nodes to zz_delt_vp_1: proporcion_asentamientos, proporcion_bosques, proporcion_matorrales, proporcion_agricultura and proporcion_pastizal discretized to 5 states.Context conditions given by Holdridge Live Zones with 31 classes, elevation and latitude. Medians used instead of means if available.",
"Training_data_set": "data",
"Results": [
    {"Absolute error (rms)": "0.0"},
    {"Error rate (%)": "0.0"},
    {"Logarithmic loss": "0.0"},
    {"Quadratic loss": "0.0"},
    {"Spherical payoff": "0.0"}
      ],
"Variables (variance reduction)": [
    {"AlturaTotal_desvest": "0.0"},
    {"AlturaTotal_media": "0.0"},
    {"DiametroCopa_media": "0.0"},
    {"DiametroNormal_media": "0.0"},
    {"Gpp_1km_wetstd": "0.0"},
    {"PsnNet_1km_drymean": "0.0"},
    {"PsnNet_1km_std": "0.0"},
    {"dem30_mean1000": "0.0"},
    {"latitude": "0.0"},
    {"ntree_fixed": "0.0"},
    {"prob_hojarasca": "0.0"},
    {"zvh_31": "0.0"},
    {"zz_delt_vp": "0.0"}
      ]
 }
}
```

##### EI_Naive_Step_n10_zvh31_boosted_oct3Cb

```javascript
{"EI_Naive_Step_n10_zvh31_boosted_oct3Cb":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "data",
"Results": [
    {"Absolute error (rms)": "0.0"},
    {"Error rate (%)": "0.0"},
    {"Logarithmic loss": "0.0"},
    {"Quadratic loss": "0.0"},
    {"Spherical payoff": "0.0"}
      ],
"Variables (variance reduction)": [
    {"AlturaTotal_desvest": "0.0"},
    {"AlturaTotal_media": "0.0"},
    {"DiametroCopa_media": "0.0"},
    {"Gpp_1km_wetstd": "0.0"},
    {"PsnNet_1km_drymean": "0.0"},
    {"dem30_mean1000": "0.0"},
    {"latitude": "0.0"},
    {"ntree_fixed": "0.0"},
    {"prob_hojarasca": "0.0"},
    {"zvh_31": "0.0"},
    {"zz_delt_vp": "0.0"}
      ]
 }
}
```

##### EI_Naive_Step_n10_zvh31_boosted_oct3CcTAN

```javascript
{"EI_Naive_Step_n10_zvh31_boosted_oct3CcTAN":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "data",
"Results": [
    {"Absolute error (rms)": "0.0"},
    {"Error rate (%)": "0.0"},
    {"Logarithmic loss": "0.0"},
    {"Quadratic loss": "0.0"},
    {"Spherical payoff": "0.0"}
      ],
"Variables (variance reduction)": [
    {"AlturaTotal_media": "0.0"},
    {"DiametroCopa_media": "0.0"},
    {"DiametroNormal_media": "0.0"},
    {"Gpp_1km_wetmean": "0.0"},
    {"Gpp_1km_wetstd": "0.0"},
    {"PsnNet_1km_drymean": "0.0"},
    {"PsnNet_1km_std": "0.0"},
    {"dem30_mean1000": "0.0"},
    {"latitude": "0.0"},
    {"ntree_fixed": "0.0"},
    {"prob_hojarasca": "0.0"},
    {"zvh_31": "0.0"},
    {"zz_delt_vp": "0.0"}
      ]
 }
}
```


##### EI_Naive_Step_n10_zvh31_boosted_oct3CdTAN

```javascript
{"EI_Naive_Step_n10_zvh31_boosted_oct3CdTAN":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "data",
"Results": [
    {"Absolute error (rms)": "0.0"},
    {"Error rate (%)": "0.0"},
    {"Logarithmic loss": "0.0"},
    {"Quadratic loss": "0.0"},
    {"Spherical payoff": "0.0"}
      ],
"Variables (variance reduction)": [
    {"AlturaTotal_media": "0.0"},
    {"DiametroCopa_media": "0.0"},
    {"DiametroNormal_media": "0.0"},
    {"Gpp_1km_wetmean": "0.0"},
    {"Gpp_1km_wetstd": "0.0"},
    {"PsnNet_1km_drymean": "0.0"},
    {"PsnNet_1km_std": "0.0"},
    {"dem30_mean1000": "0.0"},
    {"latitude": "0.0"},
    {"ntree_fixed": "0.0"},
    {"prob_hojarasca": "0.0"},
    {"zvh_31": "0.0"},
    {"zz_delt_vp_1": "0.0"}
      ]
 }
}
```

##### EI_Naive_Step_n10_zvh31_boosted_oct3CeTAN

```javascript
{"EI_Naive_Step_n10_zvh31_boosted_oct3CeTAN":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "data",
"Results": [
    {"Absolute error (rms)": "0.0"},
    {"Error rate (%)": "0.0"},
    {"Logarithmic loss": "0.0"},
    {"Quadratic loss": "0.0"},
    {"Spherical payoff": "0.0"}
      ],
"Variables (variance reduction)": [
    {"AlturaTotal_media": "0.0"},
    {"DiametroCopa_media": "0.0"},
    {"DiametroNormal_media": "0.0"},
    {"Gpp_1km_wetmean": "0.0"},
    {"Gpp_1km_wetstd": "0.0"},
    {"PsnNet_1km_drymean": "0.0"},
    {"PsnNet_1km_std": "0.0"},
    {"dem30_mean1000": "0.0"},
    {"latitude": "0.0"},
    {"ntree_fixed": "0.0"},
    {"prob_hojarasca": "0.0"},
    {"zvh_31": "0.0"},
    {"zz_delt_vp": "0.0"}
      ]
 }
}
```

##### EI_Naive_Step_n10_zvh31_peinada_sin_medias_oct4

```javascript
{"EI_Naive_Step_n10_zvh31_peinada_sin_medias_oct4":{
"Description":"Ecosystem integrity in a tree augmented network. Instrumental nodes discretized to 10 states. Context conditions given by Holdridge Live Zones with 31 classes, the standard deviation of elevation and latitude. Medians used instead of means if available. Latitude was linked to zvh_31. Some links from zvh_31 and dem30_sd1000 were deleted",
"Training data set":"bn_train_20150826_sin_NA_Boosted.csv",
"Results":[
    {"Absolute error (rms)": "2.162"},
    {"Error rate%": "23.76"},
    {"Logarithmic loss": "0.6453"},
    {"Quadratic loss": "0.3222"},
    {"Spherical payoff": "0.8085"}
      ],
"Variables (variance reduction)": [
    {"zz_delt_vp": "36.95"},
    {"AlturaFusteLimpio_median": "5.372"},
    {"proporcion_pastizal":"3.545"},
    {"proporcion_agricultura": "3.222"},
    {"Gpp_1km_wetstd": "2.74"},
    {"prob_hojarasca": "2.683"},
    {"proporcion_bosques": "1.477"},
    {"proporcion_matorrales": "1.349"},
    {"AlturaTotal_desvest": "0.8231"},
    {"AlturaFusteLimpio_desvab": "0.5186"},
    {"PsnNet_1km_std": "0.4998"},
    {"DiametroNormal_desvabs": "0.4265"},
    {"ntree_fixed": "0.3904"},   
    {"PsnNet_1km_wetstd": "0.3166"},
    {"PsnNet_1km_drymean": "0.2282"},
    {"proporcion_asentamientos": "0.2254"},
    {"DiametroNormal_desvest": "0.2022"},
    {"Gpp_1km_mean": "0.1151"},
    {"DiametroCopa_desvest": "0.08802"},
    {"DiametroCopa_mediana": "0.05998"},
    {"PsnNet_1km_mean": "0.05702"},
    {"PsnNet_1km_drystd": "0.03227"},
    {"Insectos": "0.001238"},
    {"prob_arip_pie": "0.0004874"}, 
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"}
    {"latitude": "0"},
]
 }
}
```

##### EI_Naive_Step_n5_zvh31_peinada_sin_medias_oct2_EMBB - copia

```javascript
{"EI_Naive_Step_n5_zvh31_peinada_sin_medias_oct2_EMBB - copia":{
"Description": "Ecosystem integrity in a tree augmented network. Instrumental nodes discretized to 5 states.Both dem30_sd1000 and latitude were linked to each one of the nodes.Proporciones of asentamiento, bosques, matorrales, agricultura, and pastizal were not included",

"Training_data_set": "data",
"Results": [
    {"Absolute error (rms)": "0.0"},
    {"Error rate (%)": "0.0"},
    {"Logarithmic loss": "0.0"},
    {"Quadratic loss": "0.0"},
    {"Spherical payoff": "0.0"}
      ],
"Variables (variance reduction)": [
    {"AlturaFusteLimpio_desvabs": "0.0"},
    {"AlturaFusteLimpio_mediana": "0.0"},
    {"AlturaTotal_desvest": "0.0"},
    {"DiametroCopa_desvest": "0.0"},
    {"DiametroCopa_mediana": "0.0"},
    {"DiametroNormal_desvabs": "0.0"},
    {"DiametroNormal_desvest": "0.0"},
    {"Gpp_1km_mean": "0.0"},
    {"Gpp_1km_wetstd": "0.0"},
    {"Insectos": "0.0"},
    {"PsnNet_1km_drymean": "0.0"},
    {"PsnNet_1km_drystd": "0.0"},
    {"PsnNet_1km_mean": "0.0"},
    {"PsnNet_1km_std": "0.0"},
    {"PsnNet_1km_wetmean": "0.0"},
    {"PsnNet_1km_wetstd": "0.0"},
    {"dem30_sd1000": "0.0"},
    {"latitude": "0.0"},
    {"ntree_fixed": "0.0"},
    {"prob_arip_pie": "0.0"},
    {"prob_hojarasca": "0.0"},
    {"prob_plaga": "0.0"},
    {"zvh_31": "0.0"},
    {"zz_delt_vp": "0.0"}
      ]
 }
}
```

##### EI_TAN_zvh31_con_medias_EM - boosted_1

```javascript
{"EI_TAN_zvh31_con_medias_EM - boosted_1":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "data",
"Results": [
    {"Absolute error (rms)": "0.0"},
    {"Error rate (%)": "0.0"},
    {"Logarithmic loss": "0.0"},
    {"Quadratic loss": "0.0"},
    {"Spherical payoff": "0.0"}
      ],
"Variables (variance reduction)": [
    {"AlturaFusteLimpio_desvabs": "0.0"},
    {"AlturaFusteLimpio_media": "0.0"},
    {"AlturaTotal_desvest": "0.0"},
    {"DiametroCopa_desvest": "0.0"},
    {"DiametroCopa_media": "0.0"},
    {"DiametroNormal_desvabs": "0.0"},
    {"DiametroNormal_desvest": "0.0"},
    {"Gpp_1km_mean": "0.0"},
    {"Gpp_1km_wetstd": "0.0"},
    {"PsnNet_1km_drymean": "0.0"},
    {"PsnNet_1km_drystd": "0.0"},
    {"PsnNet_1km_mean": "0.0"},
    {"PsnNet_1km_std": "0.0"},
    {"PsnNet_1km_wetstd": "0.0"},
    {"dem30_sd1000": "0.0"},
    {"latitude": "0.0"},
    {"ntree_fixed": "0.0"},
    {"prob_arip_pie": "0.0"},
    {"prob_hojarasca": "0.0"},
    {"prob_plaga": "0.0"},
    {"zvh_31": "0.0"},
    {"zz_delt_vp_1": "0.0"}
      ]
 }
}
```

##### EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript
{"EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "data",
"Results": [
    {"Absolute error (rms)": "0.0"},
    {"Error rate (%)": "0.0"},
    {"Logarithmic loss": "0.0"},
    {"Quadratic loss": "0.0"},
    {"Spherical payoff": "0.0"}
      ],
"Variables (variance reduction)": [
    {"AlturaFusteLimpio_desvabs": "0.0"},
    {"AlturaFusteLimpio_media": "0.0"},
    {"AlturaTotal_desvest": "0.0"},
    {"DiametroCopa_desvest": "0.0"},
    {"DiametroCopa_media": "0.0"},
    {"DiametroNormal_desvabs": "0.0"},
    {"DiametroNormal_desvest": "0.0"},
    {"Gpp_1km_mean": "0.0"},
    {"Gpp_1km_wetstd": "0.0"},
    {"PsnNet_1km_drymean": "0.0"},
    {"PsnNet_1km_drystd": "0.0"},
    {"PsnNet_1km_mean": "0.0"},
    {"PsnNet_1km_std": "0.0"},
    {"PsnNet_1km_wetstd": "0.0"},
    {"dem30_mean1000": "0.0"},
    {"dem30_sd1000": "0.0"},
    {"ntree_fixed": "0.0"},
    {"prob_arip_pie": "0.0"},
    {"prob_hojarasca": "0.0"},
    {"prob_plaga": "0.0"},
    {"zvh_31": "0.0"},
    {"zz_delt_vp": "0.0"}
      ]
 }
}
```

##### EI_TAN_zvh31_con_medias_EM_boo_1_sin_lat

```javascript
{"EI_TAN_zvh31_con_medias_EM_boo_1_sin_lat":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "data",
"Results": [
    {"Absolute error (rms)": "0.0"},
    {"Error rate (%)": "0.0"},
    {"Logarithmic loss": "0.0"},
    {"Quadratic loss": "0.0"},
    {"Spherical payoff": "0.0"}
      ],
"Variables (variance reduction)": [
    {"AlturaFusteLimpio_desvabs": "0.0"},
    {"AlturaFusteLimpio_media": "0.0"},
    {"AlturaTotal_desvest": "0.0"},
    {"DiametroCopa_desvest": "0.0"},
    {"DiametroCopa_media": "0.0"},
    {"DiametroNormal_desvabs": "0.0"},
    {"DiametroNormal_desvest": "0.0"},
    {"Gpp_1km_mean": "0.0"},
    {"Gpp_1km_wetstd": "0.0"},
    {"PsnNet_1km_drymean": "0.0"},
    {"PsnNet_1km_drystd": "0.0"},
    {"PsnNet_1km_mean": "0.0"},
    {"PsnNet_1km_std": "0.0"},
    {"PsnNet_1km_wetstd": "0.0"},
    {"dem30_mean1000": "0.0"},
    {"ntree_fixed": "0.0"},
    {"prob_arip_pie": "0.0"},
    {"prob_hojarasca": "0.0"},
    {"prob_plaga": "0.0"},
    {"zvh_31": "0.0"},
    {"zz_delt_vp": "0.0"}
      ]
 }
}
```