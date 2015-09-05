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
"Description":"Poner aquí la descripción del modelo en cuestión",
"training_data_set":"data",
"results":[
    {"Absolute error (rms)": "0.0"},
    {"Error rate %": "0.0"},
    {"Logarithmic loss": "0.0"},
    {"Quadratic loss": "0.0"},
    {"Spherical payoff": "0.0"}
          ],
"Variables":[  
    "AlturaTotal_desvest",
    "AlturaTotal_media",
    "DiametroCopa_media",
    "DiametroNormal_media",
    "Gpp_1km_wetstd",
    "PsnNet_1km_drymean",
    "PsnNet_1km_std",
    "dem30_mean1000",
    "latitude",
    "ntree_fixed",
    "prob_hojarasca",
    "zvh_31",
    "zz_delt_vp"
        ]
 }
}
```

##### EI_Naive_Step_n10_zvh31_boosted_oct3Cb

```javascript
{"EI_Naive_Step_n10_zvh31_boosted_oct3Cb":{  
"Description":"Poner aquí la descripción del modelo en cuestión",
"training_data_set":"data",
"results":[
    {"Absolute error (rms)": "0.0"},
    {"Error rate %": "0.0"},
    {"Logarithmic loss": "0.0"},
    {"Quadratic loss": "0.0"},
    {"Spherical payoff": "0.0"}
          ],
"Variables":[  
    "var1",
    "var2",
    "var3"
        ]
 }
}
```

##### EI_Naive_Step_n10_zvh31_boosted_oct3CcTAN

```javascript
{"EI_Naive_Step_n10_zvh31_boosted_oct3CcTAN":{  
"Description":"Poner aquí la descripción del modelo en cuestión",
"training_data_set":"data",
"results":[
    {"Absolute error (rms)": "0.0"},
    {"Error rate %": "0.0"},
    {"Logarithmic loss": "0.0"},
    {"Quadratic loss": "0.0"},
    {"Spherical payoff": "0.0"}
          ],
"Variables":[  
    "var1",
    "var2",
    "var3"
        ]
 }
}
```

##### EI_Naive_Step_n10_zvh31_boosted_oct3CdTAN

```javascript
{"EI_Naive_Step_n10_zvh31_boosted_oct3CdTAN":{  
"Description":"Poner aquí la descripción del modelo en cuestión",
"training_data_set":"data",
"results":[
    {"Absolute error (rms)": "0.0"},
    {"Error rate %": "0.0"},
    {"Logarithmic loss": "0.0"},
    {"Quadratic loss": "0.0"},
    {"Spherical payoff": "0.0"}
          ],
"Variables":[  
    "var1",
    "var2",
    "var3"
        ]
 }
}
```

##### EI_Naive_Step_n10_zvh31_boosted_oct3CeTAN

```javascript
{"EI_Naive_Step_n10_zvh31_boosted_oct3CeTAN":{  
"Description":"Poner aquí la descripción del modelo en cuestión",
"training_data_set":"data",
"results":[
    {"Absolute error (rms)": "0.0"},
    {"Error rate %": "0.0"},
    {"Logarithmic loss": "0.0"},
    {"Quadratic loss": "0.0"},
    {"Spherical payoff": "0.0"}
          ],
"Variables":[  
    "var1",
    "var2",
    "var3"
        ]
 }
}
```

##### EI_Naive_Step_n10_zvh31_peinada_sin_medias_oct4

```javascript
{"EI_Naive_Step_n10_zvh31_peinada_sin_medias_oct4":{  
"Description":"Ecosystem integrity in a tree augmented network. Instrumental nodes discretized to 10 states. Context conditions given by Holdridge Live Zones with 31 classes, the standard deviation of elevation and latitude. Medians used instead of means if available",
"Training data set":"bn_train_20150826_sin_NA_Boosted.csv",
"Results":[
    {"Absolute error (rms)": "2.162"},
    {"Error rate%": "23.76"},
    {"Logarithmic loss": "0.6453"},
    {"Quadratic loss": "0.3222"},
    {"Spherical payoff": "0.8085"}
          ],
"Variables":[
    "AlturaFusteLimpio_desvabs",
    "AlturaFusteLimpio_mediana",
    "AlturaTotal_desvest",
    "DiametroCopa_desvest",
    "DiametroCopa_mediana",
    "DiametroNormal_desvabs",
    "DiametroNormal_desvest",
    "Gpp_km_mean",
    "Gpp_km_wetstd",
    "Insectos",
    "PsnNet_km_drymean",
    "PsnNet_km_drystd",
    "PsnNet_km_mean",
    "PsnNet_km_std",
    "PsnNet_km_wetstd",
    "ntree_fixed",
    "prob_arip_pie",            
    "prob_hojarasca",
    "proporcion_agricultura",
    "proporcion_asentamientos",
    "proporcion_bosques",
    "proporcion_matorrales",
    "proporcion_pastizal",
    "zz_delt_vp",
    "zvh_31"            ]
 }
}
```

##### EI_Naive_Step_n5_zvh31_peinada_sin_medias_oct2_EMBB - copia

```javascript
{"EI_TAN_zvh31_con_medias_EM - boosted_2":{  
"Description":"Poner aquí la descripción del modelo en cuestión",
"training_data_set":"data",
"results":[
    {"Absolute error (rms)": "1.315"},
    {"Error rate %": "6.675"},
    {"Logarithmic loss": "0.1698"},
    {"Quadratic loss": "0.09447"},
    {"Spherical payoff": "0.9454"}
          ],
"Variables":[  
    "var1",
    "var2",
    "var3"
        ]
 }
}
```

##### EI_TAN_zvh31_con_medias_EM - boosted_1

```javascript
{"EI_TAN_zvh31_con_medias_EM - boosted_2":{  
"Description":"Poner aquí la descripción del modelo en cuestión",
"training_data_set":"data",
"results":[
    {"Absolute error (rms)": "1.315"},
    {"Error rate %": "6.675"},
    {"Logarithmic loss": "0.1698"},
    {"Quadratic loss": "0.09447"},
    {"Spherical payoff": "0.9454"}
          ],
"Variables":[  
    "var1",
    "var2",
    "var3"
        ]
 }
}
```

##### EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript
{"EI_TAN_zvh31_con_medias_EM - boosted_2":{  
"Description":"Poner aquí la descripción del modelo en cuestión",
"training_data_set":"data",
"results":[
    {"Absolute error (rms)": "1.315"},
    {"Error rate %": "6.675"},
    {"Logarithmic loss": "0.1698"},
    {"Quadratic loss": "0.09447"},
    {"Spherical payoff": "0.9454"}
          ],
"Variables":[  
    "var1",
    "var2",
    "var3"
        ]
 }
}
```

##### EI_TAN_zvh31_con_medias_EM_boo_1_sin_lat

```javascript
{"EI_TAN_zvh31_con_medias_EM_boo_1_sin_lat":{  
"Description":"Poner aquí la descripción del modelo en cuestión",
"training_data_set":"data",
"results":[
    {"Absolute error (rms)": "0.0"},
    {"Error rate %": "0.0"},
    {"Logarithmic loss": "0.0"},
    {"Quadratic loss": "0.0"},
    {"Spherical payoff": "0.0"}
          ],
"Variables":[  
    "var1",
    "var2",
    "var3"
        ]
 }
}
```