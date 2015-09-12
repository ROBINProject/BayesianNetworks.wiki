We selected network [EI_TAN_zvh31_con_medias_EM - boosted_2](https://github.com/ROBINProject/BayesianNetworks/wiki/Networks-logbook#ei_tan_zvh31_con_medias_em---boosted_2) as the best representation so far of Mexican Ecosystem Integrity. We did a selective elimination of nodes based on conceptual criteria. We also found that latitude was not relevant in this configuration so we eliminated it. This way we produced to further configurations labeled "A" and "B". We then carried out an spatial cross validation of these networks (data for this is in drop box in folder (_CrossValidation_data/Results_).


### Candidate networks



##### Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A

![Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_A.png)

![Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_net](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_A_net.png)

```javascript 
{"Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_20150830_sin_NA_Boosted.csv",
"Results": [
    {"Absolute error (rms)": "2.571"},
    {"Error rate (%)": "35.57"},
    {"Logarithmic loss": "0.9264"},
    {"Quadratic loss": "0.4748"},
    {"Spherical payoff": "0.7113"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "24.56"},
    {"proporcion_pastizal": "0.9815"},
    {"proporcion_agricultura": "0.804"},
    {"proporcion_asentamientos": "0.228"},
    {"DiametroNormal_media": "0.1448"},
    {"proporcion_bosques": "0.1431"},
    {"proporcion_matorrales": "0.1373"},
    {"AlturaFusteLimpio_media": "0.1333"},
    {"AlturaTotal_media": "0.1294"},
    {"AlturaFusteLimpio_desvab": "0.06362"},
    {"Gpp_1km_wetstd": "0.05883"},
    {"AlturaTotal_desvest": "0.04099"},
    {"PsnNet_1km_drymean": "0.03056"},
    {"DiametroNormal_desvabs": "0.02718"},
    {"DiametroNormal_desvest": "0.02629"},
    {"prob_hojarasca": "0.02098"},
    {"DiametroCopa_desvest": "0.01987"},
    {"DiametroCopa_media": "0.01633"},
    {"ntree_fixed": "0.009229"},
    {"PsnNet_1km_mean": "0.005015"},
    {"PsnNet_1km_std": "0.003296"},
    {"PsnNet_1km_drystd": "0.002"},
    {"prob_arip_pie": "0.001878"},
    {"PsnNet_1km_wetstd": "0.001847"},
    {"prob_plaga": "0.0003818"},
    {"Gpp_1km_mean": "0.0002273"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_B


![Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_B](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_B.png)


![Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_B_net](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_B_net.png)

```javascript 
{"Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_B":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_20150830_sin_NA_Boosted.csv",
"Results": [
    {"Absolute error (rms)": "2.69"},
    {"Error rate (%)": "40.26"},
    {"Logarithmic loss": "1.01"},
    {"Quadratic loss": "0.5216"},
    {"Spherical payoff": "0.6765"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "17.3"},
    {"proporcion_bosques": "0.4716"},
    {"proporcion_asentamientos": "0.2847"},
    {"proporcion_pastizal": "0.2561"},
    {"proporcion_agricultura": "0.2557"},
    {"AlturaFusteLimpio_media": "0.09525"},
    {"Gpp_1km_wetstd": "0.04871"},
    {"AlturaFusteLimpio_desvab": "0.03795"},
    {"prob_hojarasca": "0.03123"},
    {"AlturaTotal_desvest": "0.0227"},
    {"PsnNet_1km_drymean": "0.01589"},
    {"DiametroNormal_desvabs": "0.01423"},
    {"DiametroNormal_desvest": "0.0137"},
    {"PsnNet_1km_std": "0.01142"},
    {"DiametroCopa_desvest": "0.01022"},
    {"DiametroCopa_media": "0.008365"},
    {"PsnNet_1km_wetstd": "0.00685"},
    {"ntree_fixed": "0.005116"},
    {"PsnNet_1km_mean": "0.003735"},
    {"proporcion_matorrales": "0.003018"},
    {"PsnNet_1km_drystd": "0.002259"},
    {"Gpp_1km_mean": "0.001923"},
    {"prob_arip_pie": "0.001256"},
    {"prob_plaga": "0.0002036"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_C


![Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_C](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_C.png)


![Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_C](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_C_net.png)



```javascript 
{"Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_C":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_20150830_sin_NA_Boosted.csv",
"Results": [
    {"Absolute error (rms)": "2.689"},
    {"Error rate (%)": "39.58"},
    {"Logarithmic loss": "1.004"},
    {"Quadratic loss": "0.5168"},
    {"Spherical payoff": "0.6803"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "29.94"},
    {"DiametroNormal_media": "4.347"},
    {"proporcion_pastizal": "1.217"},
    {"proporcion_agricultura": "1.056"},
    {"proporcion_asentamientos": "0.2578"},
    {"proporcion_matorrales": "0.2491"},
    {"proporcion_bosques": "0.215"},
    {"AlturaFusteLimpio_media": "0.1434"},
    {"Gpp_1km_wetstd": "0.08375"},
    {"AlturaFusteLimpio_desvab": "0.07002"},
    {"PsnNet_1km_drymean": "0.04936"},
    {"AlturaTotal_desvest": "0.04746"},
    {"DiametroNormal_desvabs": "0.03431"},
    {"DiametroNormal_desvest": "0.03344"},
    {"prob_hojarasca": "0.02797"},
    {"DiametroCopa_desvest": "0.02738"},
    {"DiametroCopa_media": "0.02337"},
    {"ntree_fixed": "0.0143"},
    {"PsnNet_1km_mean": "0.01154"},
    {"PsnNet_1km_std": "0.01101"},
    {"PsnNet_1km_wetstd": "0.006484"},
    {"PsnNet_1km_drystd": "0.006216"},
    {"prob_arip_pie": "0.003581"},
    {"Gpp_1km_mean": "0.001168"},
    {"prob_plaga": "0.000528"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```



## Summary of results per test

### Network A

##### A_CV1_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"A_CV1_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_1_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.861"},
    {"Error rate (%)": "63.85"},
    {"Logarithmic loss": "7.798"},
    {"Quadratic loss": "0.9554"},
    {"Spherical payoff": "0.4187"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "25.12"},
    {"proporcion_pastizal": "1.295"},
    {"proporcion_agricultura": "1.147"},
    {"proporcion_matorrales": "0.2779"},
    {"proporcion_bosques": "0.2541"},
    {"proporcion_asentamientos": "0.225"},
    {"DiametroNormal_media": "0.1483"},
    {"AlturaFusteLimpio_media": "0.1314"},
    {"AlturaTotal_media": "0.1309"},
    {"Gpp_1km_wetstd": "0.06342"},
    {"AlturaFusteLimpio_desvab": "0.05883"},
    {"AlturaTotal_desvest": "0.03628"},
    {"PsnNet_1km_drymean": "0.03251"},
    {"prob_hojarasca": "0.02346"},
    {"DiametroNormal_desvabs": "0.02198"},
    {"DiametroNormal_desvest": "0.02109"},
    {"DiametroCopa_desvest": "0.01459"},
    {"DiametroCopa_media": "0.01147"},
    {"ntree_fixed": "0.005994"},
    {"PsnNet_1km_mean": "0.004828"},
    {"PsnNet_1km_std": "0.003912"},
    {"PsnNet_1km_wetstd": "0.0022"},
    {"PsnNet_1km_drystd": "0.001828"},
    {"prob_arip_pie": "0.000951"},
    {"Gpp_1km_mean": "0.0003106"},
    {"prob_plaga": "0.0002789"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### A_CV2_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"A_CV2_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_2_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.719"},
    {"Error rate (%)": "64.75"},
    {"Logarithmic loss": "7.953"},
    {"Quadratic loss": "0.9457"},
    {"Spherical payoff": "0.4244"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "24.49"},
    {"proporcion_pastizal": "1.046"},
    {"proporcion_agricultura": "0.7679"},
    {"proporcion_asentamientos": "0.2075"},
    {"proporcion_bosques": "0.1532"},
    {"DiametroNormal_media": "0.1491"},
    {"AlturaTotal_media": "0.1331"},
    {"proporcion_matorrales": "0.1279"},
    {"AlturaFusteLimpio_media": "0.1247"},
    {"AlturaFusteLimpio_desvab": "0.06086"},
    {"Gpp_1km_wetstd": "0.06048"},
    {"AlturaTotal_desvest": "0.0398"},
    {"PsnNet_1km_drymean": "0.03019"},
    {"DiametroNormal_desvabs": "0.02681"},
    {"prob_hojarasca": "0.02636"},
    {"DiametroNormal_desvest": "0.02597"},
    {"DiametroCopa_desvest": "0.02002"},
    {"DiametroCopa_media": "0.01664"},
    {"ntree_fixed": "0.009505"},
    {"PsnNet_1km_mean": "0.005452"},
    {"PsnNet_1km_std": "0.004627"},
    {"PsnNet_1km_wetstd": "0.002639"},
    {"PsnNet_1km_drystd": "0.002585"},
    {"prob_arip_pie": "0.002064"},
    {"prob_plaga": "0.0003609"},
    {"Gpp_1km_mean": "0.0003202"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### A_CV3_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"A_CV3_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_3_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.774"},
    {"Error rate (%)": "63.68"},
    {"Logarithmic loss": "7.482"},
    {"Quadratic loss": "0.9377"},
    {"Spherical payoff": "0.4281"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "30.93"},
    {"proporcion_pastizal": "1.098"},
    {"proporcion_agricultura": "0.8488"},
    {"proporcion_asentamientos": "0.236"},
    {"AlturaTotal_media": "0.1974"},
    {"proporcion_matorrales": "0.1814"},
    {"DiametroNormal_media": "0.1808"},
    {"AlturaFusteLimpio_media": "0.1805"},
    {"proporcion_bosques": "0.1601"},
    {"Gpp_1km_wetstd": "0.0841"},
    {"AlturaFusteLimpio_desvab": "0.0783"},
    {"AlturaTotal_desvest": "0.04693"},
    {"PsnNet_1km_drymean": "0.04654"},
    {"DiametroNormal_desvabs": "0.03372"},
    {"DiametroNormal_desvest": "0.0329"},
    {"DiametroCopa_desvest": "0.02767"},
    {"DiametroCopa_media": "0.02393"},
    {"prob_hojarasca": "0.02084"},
    {"ntree_fixed": "0.01732"},
    {"PsnNet_1km_mean": "0.01038"},
    {"prob_arip_pie": "0.005114"},
    {"PsnNet_1km_drystd": "0.004745"},
    {"PsnNet_1km_std": "0.003305"},
    {"PsnNet_1km_wetstd": "0.001858"},
    {"prob_plaga": "0.0006669"},
    {"Gpp_1km_mean": "9.906e-05"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### A_CV4_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"A_CV4_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_4_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.699"},
    {"Error rate (%)": "64.22"},
    {"Logarithmic loss": "7.954"},
    {"Quadratic loss": "0.9528"},
    {"Spherical payoff": "0.4206"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "31.27"},
    {"proporcion_pastizal": "2.234"},
    {"proporcion_agricultura": "2.14"},
    {"proporcion_matorrales": "0.741"},
    {"proporcion_bosques": "0.6227"},
    {"proporcion_asentamientos": "0.268"},
    {"AlturaTotal_media": "0.216"},
    {"DiametroNormal_media": "0.2142"},
    {"AlturaFusteLimpio_media": "0.1836"},
    {"AlturaFusteLimpio_desvab": "0.1034"},
    {"Gpp_1km_wetstd": "0.09808"},
    {"AlturaTotal_desvest": "0.06947"},
    {"DiametroNormal_desvabs": "0.04984"},
    {"DiametroNormal_desvest": "0.04858"},
    {"PsnNet_1km_drymean": "0.04728"},
    {"DiametroCopa_desvest": "0.03892"},
    {"DiametroCopa_media": "0.0331"},
    {"prob_hojarasca": "0.02503"},
    {"ntree_fixed": "0.01905"},
    {"PsnNet_1km_mean": "0.01309"},
    {"PsnNet_1km_drystd": "0.005758"},
    {"prob_arip_pie": "0.003959"},
    {"PsnNet_1km_std": "0.002886"},
    {"PsnNet_1km_wetstd": "0.001612"},
    {"prob_plaga": "0.0008012"},
    {"Gpp_1km_mean": "0.0002213"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### A_CV5_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"A_CV5_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_5_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.664"},
    {"Error rate (%)": "62.81"},
    {"Logarithmic loss": "7.748"},
    {"Quadratic loss": "0.9403"},
    {"Spherical payoff": "0.4287"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "25.01"},
    {"proporcion_pastizal": "1.36"},
    {"proporcion_agricultura": "1.029"},
    {"proporcion_bosques": "0.2751"},
    {"proporcion_matorrales": "0.2393"},
    {"proporcion_asentamientos": "0.2065"},
    {"AlturaTotal_media": "0.1567"},
    {"AlturaFusteLimpio_media": "0.1453"},
    {"DiametroNormal_media": "0.1416"},
    {"AlturaFusteLimpio_desvab": "0.07564"},
    {"Gpp_1km_wetstd": "0.05717"},
    {"AlturaTotal_desvest": "0.04962"},
    {"DiametroNormal_desvabs": "0.03356"},
    {"DiametroNormal_desvest": "0.03251"},
    {"DiametroCopa_desvest": "0.02471"},
    {"PsnNet_1km_drymean": "0.02235"},
    {"prob_hojarasca": "0.02145"},
    {"DiametroCopa_media": "0.02028"},
    {"ntree_fixed": "0.0112"},
    {"PsnNet_1km_std": "0.003641"},
    {"PsnNet_1km_mean": "0.003535"},
    {"prob_arip_pie": "0.002168"},
    {"PsnNet_1km_wetstd": "0.002045"},
    {"PsnNet_1km_drystd": "0.001373"},
    {"prob_plaga": "0.0004634"},
    {"Gpp_1km_mean": "0.0002716"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### A_CV6_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"A_CV6_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_6_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.875"},
    {"Error rate (%)": "62.73"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "0.9335"},
    {"Spherical payoff": "0.4325"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "25.21"},
    {"proporcion_pastizal": "2.234"},
    {"proporcion_agricultura": "1.65"},
    {"proporcion_bosques": "0.6122"},
    {"proporcion_matorrales": "0.5786"},
    {"proporcion_asentamientos": "0.2478"},
    {"DiametroNormal_media": "0.2387"},
    {"AlturaFusteLimpio_media": "0.1647"},
    {"AlturaTotal_media": "0.1242"},
    {"AlturaFusteLimpio_desvab": "0.08444"},
    {"AlturaTotal_desvest": "0.05651"},
    {"Gpp_1km_wetstd": "0.05421"},
    {"DiametroNormal_desvabs": "0.04313"},
    {"DiametroNormal_desvest": "0.04223"},
    {"DiametroCopa_desvest": "0.03627"},
    {"PsnNet_1km_drymean": "0.03463"},
    {"DiametroCopa_media": "0.03167"},
    {"ntree_fixed": "0.02121"},
    {"prob_hojarasca": "0.01549"},
    {"PsnNet_1km_mean": "0.008415"},
    {"prob_arip_pie": "0.005969"},
    {"PsnNet_1km_drystd": "0.001503"},
    {"Gpp_1km_mean": "0.001091"},
    {"prob_plaga": "0.0007694"},
    {"PsnNet_1km_std": "0.0003492"},
    {"PsnNet_1km_wetstd": "0.0001554"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### A_CV7_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"A_CV7_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_7_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.792"},
    {"Error rate (%)": "63.76"},
    {"Logarithmic loss": "7.459"},
    {"Quadratic loss": "0.9524"},
    {"Spherical payoff": "0.421"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "30.94"},
    {"proporcion_pastizal": "1.137"},
    {"proporcion_agricultura": "0.9259"},
    {"DiametroNormal_media": "0.2453"},
    {"proporcion_asentamientos": "0.2389"},
    {"proporcion_matorrales": "0.1925"},
    {"AlturaTotal_media": "0.1803"},
    {"proporcion_bosques": "0.1393"},
    {"AlturaFusteLimpio_media": "0.1352"},
    {"Gpp_1km_wetstd": "0.08458"},
    {"AlturaFusteLimpio_desvab": "0.06474"},
    {"PsnNet_1km_drymean": "0.04369"},
    {"AlturaTotal_desvest": "0.04335"},
    {"DiametroNormal_desvabs": "0.02986"},
    {"DiametroNormal_desvest": "0.02897"},
    {"DiametroCopa_desvest": "0.02217"},
    {"DiametroCopa_media": "0.01836"},
    {"prob_hojarasca": "0.01649"},
    {"ntree_fixed": "0.01035"},
    {"PsnNet_1km_mean": "0.009511"},
    {"PsnNet_1km_drystd": "0.004386"},
    {"PsnNet_1km_std": "0.002245"},
    {"prob_arip_pie": "0.00194"},
    {"PsnNet_1km_wetstd": "0.00112"},
    {"prob_plaga": "0.0004418"},
    {"Gpp_1km_mean": "0.0004299"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### A_CV8_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"A_CV8_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_8_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.759"},
    {"Error rate (%)": "63.56"},
    {"Logarithmic loss": "7.434"},
    {"Quadratic loss": "0.9464"},
    {"Spherical payoff": "0.4267"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "31.14"},
    {"proporcion_agricultura": "0.8691"},
    {"proporcion_bosques": "0.7418"},
    {"proporcion_asentamientos": "0.7391"},
    {"proporcion_matorrales": "0.7228"},
    {"proporcion_pastizal": "0.6404"},
    {"AlturaFusteLimpio_media": "0.119"},
    {"AlturaTotal_media": "0.1166"},
    {"DiametroNormal_media": "0.1092"},
    {"Gpp_1km_wetstd": "0.05466"},
    {"prob_hojarasca": "0.04957"},
    {"PsnNet_1km_drymean": "0.04833"},
    {"AlturaFusteLimpio_desvab": "0.02928"},
    {"AlturaTotal_desvest": "0.01722"},
    {"DiametroNormal_desvabs": "0.008272"},
    {"DiametroNormal_desvest": "0.007742"},
    {"PsnNet_1km_mean": "0.007099"},
    {"PsnNet_1km_std": "0.005776"},
    {"DiametroCopa_desvest": "0.003853"},
    {"PsnNet_1km_wetstd": "0.003529"},
    {"DiametroCopa_media": "0.002359"},
    {"ntree_fixed": "0.002192"},
    {"PsnNet_1km_drystd": "0.001807"},
    {"Gpp_1km_mean": "0.001476"},
    {"prob_arip_pie": "0.000924"},
    {"prob_plaga": "7.985e-05"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### A_CV9_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"A_CV9_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_9_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.849"},
    {"Error rate (%)": "65.4"},
    {"Logarithmic loss": "7.732"},
    {"Quadratic loss": "0.9706"},
    {"Spherical payoff": "0.4094"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "24.32"},
    {"proporcion_pastizal": "0.8296"},
    {"proporcion_agricultura": "0.8176"},
    {"proporcion_asentamientos": "0.2343"},
    {"proporcion_bosques": "0.1578"},
    {"proporcion_matorrales": "0.1297"},
    {"DiametroNormal_media": "0.1061"},
    {"AlturaTotal_media": "0.08139"},
    {"AlturaFusteLimpio_media": "0.07672"},
    {"Gpp_1km_wetstd": "0.0634"},
    {"AlturaFusteLimpio_desvab": "0.03626"},
    {"PsnNet_1km_drymean": "0.02754"},
    {"AlturaTotal_desvest": "0.02516"},
    {"prob_hojarasca": "0.02279"},
    {"DiametroNormal_desvabs": "0.01899"},
    {"DiametroNormal_desvest": "0.01858"},
    {"DiametroCopa_desvest": "0.01563"},
    {"DiametroCopa_media": "0.0135"},
    {"ntree_fixed": "0.008467"},
    {"PsnNet_1km_mean": "0.004976"},
    {"PsnNet_1km_std": "0.004733"},
    {"PsnNet_1km_wetstd": "0.002736"},
    {"PsnNet_1km_drystd": "0.002287"},
    {"prob_arip_pie": "0.002067"},
    {"prob_plaga": "0.0003296"},
    {"Gpp_1km_mean": "0.0001574"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### A_CV10_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"A_CV10_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_10_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.865"},
    {"Error rate (%)": "63.61"},
    {"Logarithmic loss": "7.434"},
    {"Quadratic loss": "0.9392"},
    {"Spherical payoff": "0.4254"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "24.43"},
    {"proporcion_pastizal": "1.017"},
    {"proporcion_agricultura": "0.7545"},
    {"proporcion_asentamientos": "0.2382"},
    {"proporcion_bosques": "0.1642"},
    {"DiametroNormal_media": "0.1511"},
    {"AlturaFusteLimpio_media": "0.1469"},
    {"proporcion_matorrales": "0.1342"},
    {"AlturaTotal_media": "0.1316"},
    {"AlturaFusteLimpio_desvab": "0.07257"},
    {"Gpp_1km_wetstd": "0.05271"},
    {"AlturaTotal_desvest": "0.04461"},
    {"PsnNet_1km_drymean": "0.03276"},
    {"DiametroNormal_desvabs": "0.02972"},
    {"DiametroNormal_desvest": "0.02877"},
    {"prob_hojarasca": "0.02792"},
    {"DiametroCopa_desvest": "0.02219"},
    {"DiametroCopa_media": "0.01837"},
    {"ntree_fixed": "0.01125"},
    {"PsnNet_1km_mean": "0.006087"},
    {"PsnNet_1km_std": "0.00453"},
    {"PsnNet_1km_drystd": "0.003338"},
    {"PsnNet_1km_wetstd": "0.002617"},
    {"prob_arip_pie": "0.002607"},
    {"prob_plaga": "0.0004602"},
    {"Gpp_1km_mean": "0.0003224"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```

### Network B

##### B_CV1_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"B_CV1_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_1_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.663"},
    {"Error rate (%)": "64.28"},
    {"Logarithmic loss": "5.701"},
    {"Quadratic loss": "0.9057"},
    {"Spherical payoff": "0.4354"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "16.93"},
    {"proporcion_agricultura": "0.4212"},
    {"proporcion_pastizal": "0.3904"},
    {"proporcion_bosques": "0.3379"},
    {"proporcion_asentamientos": "0.2673"},
    {"AlturaFusteLimpio_media": "0.08794"},
    {"Gpp_1km_wetstd": "0.04889"},
    {"AlturaFusteLimpio_desvab": "0.03297"},
    {"prob_hojarasca": "0.03239"},
    {"PsnNet_1km_drymean": "0.02179"},
    {"AlturaTotal_desvest": "0.01862"},
    {"PsnNet_1km_std": "0.01187"},
    {"DiametroNormal_desvabs": "0.0101"},
    {"DiametroNormal_desvest": "0.009577"},
    {"PsnNet_1km_wetstd": "0.007031"},
    {"DiametroCopa_desvest": "0.006118"},
    {"PsnNet_1km_mean": "0.006071"},
    {"proporcion_matorrales": "0.005454"},
    {"DiametroCopa_media": "0.004608"},
    {"PsnNet_1km_drystd": "0.004153"},
    {"ntree_fixed": "0.002359"},
    {"Gpp_1km_mean": "0.002015"},
    {"prob_arip_pie": "0.0004359"},
    {"prob_plaga": "0.0001067"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### B_CV2_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"B_CV2_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_2_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.589"},
    {"Error rate (%)": "64.19"},
    {"Logarithmic loss": "5.712"},
    {"Quadratic loss": "0.9018"},
    {"Spherical payoff": "0.4367"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "17.53"},
    {"proporcion_bosques": "0.5284"},
    {"proporcion_asentamientos": "0.2751"},
    {"proporcion_pastizal": "0.2554"},
    {"proporcion_agricultura": "0.2272"},
    {"AlturaFusteLimpio_media": "0.09355"},
    {"Gpp_1km_wetstd": "0.04663"},
    {"AlturaFusteLimpio_desvab": "0.0387"},
    {"prob_hojarasca": "0.03053"},
    {"AlturaTotal_desvest": "0.02311"},
    {"PsnNet_1km_drymean": "0.02083"},
    {"DiametroNormal_desvabs": "0.01448"},
    {"DiametroNormal_desvest": "0.01394"},
    {"DiametroCopa_desvest": "0.0105"},
    {"DiametroCopa_media": "0.008659"},
    {"PsnNet_1km_std": "0.007693"},
    {"ntree_fixed": "0.005399"},
    {"PsnNet_1km_wetstd": "0.004516"},
    {"PsnNet_1km_mean": "0.00328"},
    {"proporcion_matorrales": "0.002102"},
    {"PsnNet_1km_drystd": "0.00144"},
    {"Gpp_1km_mean": "0.001427"},
    {"prob_arip_pie": "0.001395"},
    {"prob_plaga": "0.0001995"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### B_CV3_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"B_CV3_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_3_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.583"},
    {"Error rate (%)": "62.79"},
    {"Logarithmic loss": "5.42"},
    {"Quadratic loss": "0.8845"},
    {"Spherical payoff": "0.4485"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "17.2"},
    {"proporcion_bosques": "0.6041"},
    {"proporcion_asentamientos": "0.2772"},
    {"proporcion_pastizal": "0.1856"},
    {"proporcion_agricultura": "0.1828"},
    {"AlturaFusteLimpio_media": "0.1175"},
    {"AlturaFusteLimpio_desvab": "0.04968"},
    {"Gpp_1km_wetstd": "0.04411"},
    {"AlturaTotal_desvest": "0.03046"},
    {"prob_hojarasca": "0.02694"},
    {"DiametroNormal_desvabs": "0.02114"},
    {"DiametroNormal_desvest": "0.02057"},
    {"PsnNet_1km_drymean": "0.01767"},
    {"DiametroCopa_desvest": "0.01686"},
    {"DiametroCopa_media": "0.01442"},
    {"proporcion_matorrales": "0.01107"},
    {"ntree_fixed": "0.01014"},
    {"PsnNet_1km_std": "0.007428"},
    {"PsnNet_1km_wetstd": "0.004406"},
    {"PsnNet_1km_mean": "0.003593"},
    {"prob_arip_pie": "0.002961"},
    {"PsnNet_1km_drystd": "0.001797"},
    {"Gpp_1km_mean": "0.00141"},
    {"prob_plaga": "0.0003886"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### B_CV4_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"B_CV4_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_4_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.657"},
    {"Error rate (%)": "63.56"},
    {"Logarithmic loss": "5.744"},
    {"Quadratic loss": "0.9077"},
    {"Spherical payoff": "0.4354"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "24.4"},
    {"proporcion_pastizal": "0.7816"},
    {"proporcion_agricultura": "0.7406"},
    {"proporcion_asentamientos": "0.3226"},
    {"AlturaFusteLimpio_media": "0.1656"},
    {"proporcion_bosques": "0.1619"},
    {"proporcion_matorrales": "0.1336"},
    {"AlturaFusteLimpio_desvab": "0.08203"},
    {"Gpp_1km_wetstd": "0.0737"},
    {"AlturaTotal_desvest": "0.05309"},
    {"DiametroNormal_desvabs": "0.03679"},
    {"DiametroNormal_desvest": "0.03576"},
    {"prob_hojarasca": "0.02985"},
    {"DiametroCopa_desvest": "0.02835"},
    {"PsnNet_1km_drymean": "0.02555"},
    {"DiametroCopa_media": "0.024"},
    {"ntree_fixed": "0.01464"},
    {"PsnNet_1km_std": "0.01065"},
    {"PsnNet_1km_mean": "0.007822"},
    {"PsnNet_1km_wetstd": "0.006244"},
    {"PsnNet_1km_drystd": "0.00459"},
    {"prob_arip_pie": "0.003437"},
    {"Gpp_1km_mean": "0.0009833"},
    {"prob_plaga": "0.0005999"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### B_CV5_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"B_CV5_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_5_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.497"},
    {"Error rate (%)": "63.28"},
    {"Logarithmic loss": "5.625"},
    {"Quadratic loss": "0.8846"},
    {"Spherical payoff": "0.4468"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "16.94"},
    {"proporcion_pastizal": "0.4309"},
    {"proporcion_agricultura": "0.3729"},
    {"proporcion_bosques": "0.296"},
    {"proporcion_asentamientos": "0.2654"},
    {"AlturaFusteLimpio_media": "0.08536"},
    {"Gpp_1km_wetstd": "0.04924"},
    {"AlturaFusteLimpio_desvab": "0.03509"},
    {"prob_hojarasca": "0.03468"},
    {"AlturaTotal_desvest": "0.01986"},
    {"PsnNet_1km_drymean": "0.0134"},
    {"PsnNet_1km_std": "0.01297"},
    {"DiametroNormal_desvabs": "0.01077"},
    {"DiametroNormal_desvest": "0.01021"},
    {"PsnNet_1km_wetstd": "0.007766"},
    {"DiametroCopa_desvest": "0.006306"},
    {"proporcion_matorrales": "0.005877"},
    {"DiametroCopa_media": "0.004622"},
    {"PsnNet_1km_mean": "0.004524"},
    {"PsnNet_1km_drystd": "0.003043"},
    {"Gpp_1km_mean": "0.002742"},
    {"ntree_fixed": "0.002312"},
    {"prob_arip_pie": "0.0003779"},
    {"prob_plaga": "0.000108"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### B_CV6_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"B_CV6_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_6_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.603"},
    {"Error rate (%)": "62.35"},
    {"Logarithmic loss": "5.224"},
    {"Quadratic loss": "0.8849"},
    {"Spherical payoff": "0.4494"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "15.45"},
    {"proporcion_pastizal": "0.9662"},
    {"proporcion_agricultura": "0.7843"},
    {"proporcion_asentamientos": "0.2893"},
    {"proporcion_bosques": "0.1384"},
    {"proporcion_matorrales": "0.1284"},
    {"AlturaFusteLimpio_media": "0.07176"},
    {"Gpp_1km_wetstd": "0.02988"},
    {"AlturaFusteLimpio_desvab": "0.02958"},
    {"PsnNet_1km_drymean": "0.02108"},
    {"AlturaTotal_desvest": "0.01683"},
    {"prob_hojarasca": "0.01109"},
    {"DiametroNormal_desvabs": "0.01089"},
    {"DiametroNormal_desvest": "0.01053"},
    {"DiametroCopa_desvest": "0.008302"},
    {"DiametroCopa_media": "0.007015"},
    {"PsnNet_1km_mean": "0.004901"},
    {"ntree_fixed": "0.004762"},
    {"PsnNet_1km_std": "0.002052"},
    {"prob_arip_pie": "0.001345"},
    {"PsnNet_1km_wetstd": "0.001241"},
    {"PsnNet_1km_drystd": "0.001149"},
    {"Gpp_1km_mean": "0.0004861"},
    {"prob_plaga": "0.00018"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### B_CV7_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"B_CV7_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_7_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.683"},
    {"Error rate (%)": "63.57"},
    {"Logarithmic loss": "5.46"},
    {"Quadratic loss": "0.8993"},
    {"Spherical payoff": "0.4395"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "19.88"},
    {"proporcion_bosques": "0.6472"},
    {"proporcion_asentamientos": "0.3514"},
    {"proporcion_agricultura": "0.216"},
    {"proporcion_pastizal": "0.2014"},
    {"AlturaFusteLimpio_media": "0.09375"},
    {"Gpp_1km_wetstd": "0.06104"},
    {"AlturaFusteLimpio_desvab": "0.03206"},
    {"prob_hojarasca": "0.02491"},
    {"PsnNet_1km_drymean": "0.0193"},
    {"AlturaTotal_desvest": "0.01844"},
    {"PsnNet_1km_std": "0.01257"},
    {"DiametroNormal_desvabs": "0.009931"},
    {"DiametroNormal_desvest": "0.009398"},
    {"PsnNet_1km_wetstd": "0.007306"},
    {"proporcion_matorrales": "0.006703"},
    {"DiametroCopa_desvest": "0.00581"},
    {"PsnNet_1km_mean": "0.00462"},
    {"DiametroCopa_media": "0.004283"},
    {"PsnNet_1km_drystd": "0.002475"},
    {"ntree_fixed": "0.002145"},
    {"Gpp_1km_mean": "0.001467"},
    {"prob_arip_pie": "0.0003894"},
    {"prob_plaga": "9.402e-05"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### B_CV8_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"B_CV8_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_8_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.656"},
    {"Error rate (%)": "63.98"},
    {"Logarithmic loss": "5.363"},
    {"Quadratic loss": "0.9096"},
    {"Spherical payoff": "0.4352"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "18.05"},
    {"proporcion_bosques": "1.402"},
    {"proporcion_asentamientos": "0.319"},
    {"proporcion_matorrales": "0.1462"},
    {"AlturaFusteLimpio_media": "0.08139"},
    {"Gpp_1km_wetstd": "0.05419"},
    {"proporcion_agricultura": "0.05361"},
    {"prob_hojarasca": "0.05033"},
    {"PsnNet_1km_drymean": "0.02676"},
    {"proporcion_pastizal": "0.0229"},
    {"AlturaFusteLimpio_desvab": "0.01932"},
    {"PsnNet_1km_std": "0.01687"},
    {"AlturaTotal_desvest": "0.01044"},
    {"PsnNet_1km_wetstd": "0.01021"},
    {"PsnNet_1km_mean": "0.005499"},
    {"DiametroNormal_desvabs": "0.004811"},
    {"DiametroNormal_desvest": "0.004473"},
    {"Gpp_1km_mean": "0.003521"},
    {"PsnNet_1km_drystd": "0.002654"},
    {"DiametroCopa_desvest": "0.002272"},
    {"DiametroCopa_media": "0.001436"},
    {"ntree_fixed": "0.0005411"},
    {"prob_arip_pie": "6.97e-05"},
    {"prob_plaga": "2.393e-05"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### B_CV9_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"B_CV9_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_9_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.705"},
    {"Error rate (%)": "64.84"},
    {"Logarithmic loss": "5.825"},
    {"Quadratic loss": "0.9192"},
    {"Spherical payoff": "0.4295"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "16.7"},
    {"proporcion_bosques": "0.4154"},
    {"proporcion_agricultura": "0.2922"},
    {"proporcion_asentamientos": "0.2821"},
    {"proporcion_pastizal": "0.2095"},
    {"AlturaFusteLimpio_media": "0.05765"},
    {"Gpp_1km_wetstd": "0.05341"},
    {"prob_hojarasca": "0.03417"},
    {"AlturaFusteLimpio_desvab": "0.02144"},
    {"PsnNet_1km_drymean": "0.01699"},
    {"AlturaTotal_desvest": "0.01381"},
    {"PsnNet_1km_std": "0.01312"},
    {"DiametroNormal_desvabs": "0.01021"},
    {"DiametroNormal_desvest": "0.009978"},
    {"DiametroCopa_desvest": "0.008543"},
    {"PsnNet_1km_wetstd": "0.007941"},
    {"DiametroCopa_media": "0.007442"},
    {"ntree_fixed": "0.005356"},
    {"PsnNet_1km_mean": "0.004722"},
    {"PsnNet_1km_drystd": "0.003259"},
    {"proporcion_matorrales": "0.002026"},
    {"Gpp_1km_mean": "0.001998"},
    {"prob_arip_pie": "0.001564"},
    {"prob_plaga": "0.0001984"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### B_CV10_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"B_CV10_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_10_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.649"},
    {"Error rate (%)": "62.58"},
    {"Logarithmic loss": "5.313"},
    {"Quadratic loss": "0.8838"},
    {"Spherical payoff": "0.4484"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "17.16"},
    {"proporcion_bosques": "0.5193"},
    {"proporcion_asentamientos": "0.2956"},
    {"proporcion_pastizal": "0.2771"},
    {"proporcion_agricultura": "0.2248"},
    {"AlturaFusteLimpio_media": "0.09739"},
    {"Gpp_1km_wetstd": "0.05074"},
    {"AlturaFusteLimpio_desvab": "0.04145"},
    {"prob_hojarasca": "0.03927"},
    {"AlturaTotal_desvest": "0.02456"},
    {"PsnNet_1km_drymean": "0.01926"},
    {"DiametroNormal_desvabs": "0.01532"},
    {"PsnNet_1km_std": "0.0149"},
    {"DiametroNormal_desvest": "0.01474"},
    {"DiametroCopa_desvest": "0.01086"},
    {"PsnNet_1km_wetstd": "0.009099"},
    {"DiametroCopa_media": "0.008794"},
    {"ntree_fixed": "0.005387"},
    {"PsnNet_1km_mean": "0.004922"},
    {"proporcion_matorrales": "0.004434"},
    {"PsnNet_1km_drystd": "0.003469"},
    {"Gpp_1km_mean": "0.002702"},
    {"prob_arip_pie": "0.001279"},
    {"prob_plaga": "0.0002193"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```

### Network C

##### C_CV1_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"C_CV1_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_1_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.658"},
    {"Error rate (%)": "64.04"},
    {"Logarithmic loss": "5.71"},
    {"Quadratic loss": "0.9056"},
    {"Spherical payoff": "0.4365"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "27.73"},
    {"DiametroNormal_media": "4.329"},
    {"proporcion_pastizal": "1.325"},
    {"proporcion_agricultura": "1.053"},
    {"proporcion_bosques": "0.2564"},
    {"proporcion_asentamientos": "0.2501"},
    {"proporcion_matorrales": "0.2462"},
    {"AlturaFusteLimpio_media": "0.1227"},
    {"Gpp_1km_wetstd": "0.07333"},
    {"AlturaFusteLimpio_desvab": "0.04914"},
    {"PsnNet_1km_drymean": "0.03192"},
    {"prob_hojarasca": "0.0312"},
    {"AlturaTotal_desvest": "0.03109"},
    {"DiametroNormal_desvabs": "0.01857"},
    {"DiametroNormal_desvest": "0.01781"},
    {"PsnNet_1km_std": "0.0126"},
    {"DiametroCopa_desvest": "0.01182"},
    {"DiametroCopa_media": "0.009058"},
    {"PsnNet_1km_wetstd": "0.007306"},
    {"PsnNet_1km_mean": "0.006273"},
    {"ntree_fixed": "0.004569"},
    {"PsnNet_1km_drystd": "0.003269"},
    {"Gpp_1km_mean": "0.001327"},
    {"prob_arip_pie": "0.0005403"},
    {"prob_plaga": "0.0002139"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### C_CV2_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"C_CV2_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_2_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.592"},
    {"Error rate (%)": "63.58"},
    {"Logarithmic loss": "5.703"},
    {"Quadratic loss": "0.8989"},
    {"Spherical payoff": "0.4412"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "16.71"},
    {"proporcion_bosques": "0.423"},
    {"DiametroNormal_media": "0.3675"},
    {"proporcion_pastizal": "0.3318"},
    {"proporcion_agricultura": "0.259"},
    {"proporcion_asentamientos": "0.1958"},
    {"AlturaFusteLimpio_media": "0.07224"},
    {"Gpp_1km_wetstd": "0.04723"},
    {"prob_hojarasca": "0.02857"},
    {"AlturaFusteLimpio_desvab": "0.02731"},
    {"PsnNet_1km_drymean": "0.01745"},
    {"AlturaTotal_desvest": "0.01559"},
    {"PsnNet_1km_std": "0.008743"},
    {"DiametroNormal_desvabs": "0.008217"},
    {"DiametroNormal_desvest": "0.007762"},
    {"PsnNet_1km_wetstd": "0.005154"},
    {"DiametroCopa_desvest": "0.004702"},
    {"proporcion_matorrales": "0.004304"},
    {"PsnNet_1km_mean": "0.003645"},
    {"DiametroCopa_media": "0.003411"},
    {"PsnNet_1km_drystd": "0.002095"},
    {"ntree_fixed": "0.001624"},
    {"Gpp_1km_mean": "0.001408"},
    {"prob_arip_pie": "0.0002621"},
    {"prob_plaga": "7.035e-05"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### C_CV3_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"C_CV3_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_3_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.588"},
    {"Error rate (%)": "62.37"},
    {"Logarithmic loss": "5.412"},
    {"Quadratic loss": "0.8821"},
    {"Spherical payoff": "0.4515"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "32.43"},
    {"DiametroNormal_media": "5.691"},
    {"proporcion_pastizal": "1.548"},
    {"proporcion_agricultura": "1.024"},
    {"proporcion_matorrales": "0.2839"},
    {"proporcion_asentamientos": "0.2708"},
    {"proporcion_bosques": "0.2479"},
    {"AlturaFusteLimpio_media": "0.199"},
    {"AlturaFusteLimpio_desvab": "0.1003"},
    {"Gpp_1km_wetstd": "0.0923"},
    {"AlturaTotal_desvest": "0.07017"},
    {"DiametroNormal_desvabs": "0.05394"},
    {"PsnNet_1km_drymean": "0.05342"},
    {"DiametroNormal_desvest": "0.05286"},
    {"DiametroCopa_desvest": "0.04519"},
    {"DiametroCopa_media": "0.03925"},
    {"ntree_fixed": "0.02578"},
    {"prob_hojarasca": "0.02458"},
    {"PsnNet_1km_mean": "0.01317"},
    {"PsnNet_1km_std": "0.01061"},
    {"prob_arip_pie": "0.007079"},
    {"PsnNet_1km_drystd": "0.007007"},
    {"PsnNet_1km_wetstd": "0.006252"},
    {"Gpp_1km_mean": "0.0009669"},
    {"prob_plaga": "0.0009534"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### C_CV4_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"C_CV4_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_4_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.654"},
    {"Error rate (%)": "62.77"},
    {"Logarithmic loss": "5.741"},
    {"Quadratic loss": "0.905"},
    {"Spherical payoff": "0.4397"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "32.51"},
    {"DiametroNormal_media": "5.288"},
    {"proporcion_pastizal": "1.308"},
    {"proporcion_agricultura": "1.05"},
    {"proporcion_asentamientos": "0.2594"},
    {"proporcion_matorrales": "0.2207"},
    {"proporcion_bosques": "0.1861"},
    {"AlturaFusteLimpio_media": "0.1686"},
    {"Gpp_1km_wetstd": "0.1077"},
    {"AlturaFusteLimpio_desvab": "0.08776"},
    {"AlturaTotal_desvest": "0.05781"},
    {"PsnNet_1km_drymean": "0.05143"},
    {"DiametroNormal_desvabs": "0.03929"},
    {"DiametroNormal_desvest": "0.03811"},
    {"prob_hojarasca": "0.03475"},
    {"DiametroCopa_desvest": "0.0296"},
    {"DiametroCopa_media": "0.02482"},
    {"PsnNet_1km_mean": "0.01417"},
    {"ntree_fixed": "0.01396"},
    {"PsnNet_1km_std": "0.01329"},
    {"PsnNet_1km_drystd": "0.007805"},
    {"PsnNet_1km_wetstd": "0.007776"},
    {"prob_arip_pie": "0.00312"},
    {"Gpp_1km_mean": "0.001211"},
    {"prob_plaga": "0.0005428"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### C_CV5_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"C_CV5_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_5_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.52"},
    {"Error rate (%)": "61.83"},
    {"Logarithmic loss": "5.626"},
    {"Quadratic loss": "0.8804"},
    {"Spherical payoff": "0.452"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "30.06"},
    {"DiametroNormal_media": "4.92"},
    {"proporcion_pastizal": "1.867"},
    {"proporcion_agricultura": "1.293"},
    {"proporcion_bosques": "0.4846"},
    {"proporcion_matorrales": "0.4217"},
    {"proporcion_asentamientos": "0.2268"},
    {"AlturaFusteLimpio_media": "0.1359"},
    {"Gpp_1km_wetstd": "0.08477"},
    {"AlturaFusteLimpio_desvab": "0.06983"},
    {"AlturaTotal_desvest": "0.04617"},
    {"PsnNet_1km_drymean": "0.0318"},
    {"DiametroNormal_desvabs": "0.03164"},
    {"DiametroNormal_desvest": "0.03068"},
    {"prob_hojarasca": "0.02787"},
    {"DiametroCopa_desvest": "0.02379"},
    {"DiametroCopa_media": "0.01972"},
    {"PsnNet_1km_std": "0.01107"},
    {"ntree_fixed": "0.01093"},
    {"PsnNet_1km_mean": "0.009455"},
    {"PsnNet_1km_wetstd": "0.006508"},
    {"PsnNet_1km_drystd": "0.004238"},
    {"prob_arip_pie": "0.002322"},
    {"Gpp_1km_mean": "0.001511"},
    {"prob_plaga": "0.0004236"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### C_CV6_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"C_CV6_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_6_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.582"},
    {"Error rate (%)": "61.23"},
    {"Logarithmic loss": "5.223"},
    {"Quadratic loss": "0.8853"},
    {"Spherical payoff": "0.4526"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "31.16"},
    {"DiametroNormal_media": "5.837"},
    {"proporcion_pastizal": "3.478"},
    {"proporcion_agricultura": "2.551"},
    {"proporcion_bosques": "1.485"},
    {"proporcion_matorrales": "1.205"},
    {"proporcion_asentamientos": "0.2537"},
    {"AlturaFusteLimpio_media": "0.1428"},
    {"AlturaFusteLimpio_desvab": "0.07722"},
    {"Gpp_1km_wetstd": "0.06628"},
    {"PsnNet_1km_drymean": "0.06562"},
    {"AlturaTotal_desvest": "0.0565"},
    {"DiametroNormal_desvabs": "0.04624"},
    {"DiametroNormal_desvest": "0.04549"},
    {"DiametroCopa_desvest": "0.04027"},
    {"DiametroCopa_media": "0.03555"},
    {"ntree_fixed": "0.02334"},
    {"prob_hojarasca": "0.01905"},
    {"PsnNet_1km_mean": "0.01668"},
    {"prob_arip_pie": "0.006441"},
    {"PsnNet_1km_drystd": "0.003341"},
    {"PsnNet_1km_std": "0.001118"},
    {"prob_plaga": "0.0008354"},
    {"PsnNet_1km_wetstd": "0.0006356"},
    {"Gpp_1km_mean": "0.0003737"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### C_CV7_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"C_CV7_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_7_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.66"},
    {"Error rate (%)": "62.49"},
    {"Logarithmic loss": "5.455"},
    {"Quadratic loss": "0.8966"},
    {"Spherical payoff": "0.4438"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "31.88"},
    {"DiametroNormal_media": "5.345"},
    {"proporcion_pastizal": "1.489"},
    {"proporcion_agricultura": "1.037"},
    {"proporcion_matorrales": "0.2734"},
    {"proporcion_asentamientos": "0.2696"},
    {"proporcion_bosques": "0.2234"},
    {"AlturaFusteLimpio_media": "0.1537"},
    {"Gpp_1km_wetstd": "0.09671"},
    {"AlturaFusteLimpio_desvab": "0.06862"},
    {"PsnNet_1km_drymean": "0.04699"},
    {"AlturaTotal_desvest": "0.04556"},
    {"DiametroNormal_desvabs": "0.03184"},
    {"DiametroNormal_desvest": "0.03093"},
    {"DiametroCopa_desvest": "0.02462"},
    {"DiametroCopa_media": "0.02079"},
    {"prob_hojarasca": "0.01948"},
    {"PsnNet_1km_mean": "0.013"},
    {"ntree_fixed": "0.01246"},
    {"PsnNet_1km_std": "0.009809"},
    {"PsnNet_1km_drystd": "0.00636"},
    {"PsnNet_1km_wetstd": "0.005529"},
    {"prob_arip_pie": "0.003068"},
    {"prob_plaga": "0.0004686"},
    {"Gpp_1km_mean": "0.0002686"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### C_CV8_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"C_CV8_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_8_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.659"},
    {"Error rate (%)": "62.9"},
    {"Logarithmic loss": "5.384"},
    {"Quadratic loss": "0.9059"},
    {"Spherical payoff": "0.4405"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "17.74"},
    {"proporcion_bosques": "1.377"},
    {"DiametroNormal_media": "0.3687"},
    {"proporcion_asentamientos": "0.2985"},
    {"proporcion_matorrales": "0.09508"},
    {"AlturaFusteLimpio_media": "0.07227"},
    {"proporcion_agricultura": "0.06134"},
    {"Gpp_1km_wetstd": "0.05117"},
    {"prob_hojarasca": "0.04013"},
    {"PsnNet_1km_drymean": "0.02588"},
    {"proporcion_pastizal": "0.02307"},
    {"AlturaFusteLimpio_desvab": "0.01762"},
    {"PsnNet_1km_std": "0.01467"},
    {"AlturaTotal_desvest": "0.009823"},
    {"PsnNet_1km_wetstd": "0.00888"},
    {"PsnNet_1km_mean": "0.004879"},
    {"DiametroNormal_desvabs": "0.004523"},
    {"DiametroNormal_desvest": "0.004208"},
    {"Gpp_1km_mean": "0.002766"},
    {"PsnNet_1km_drystd": "0.002402"},
    {"DiametroCopa_desvest": "0.001947"},
    {"DiametroCopa_media": "0.001107"},
    {"ntree_fixed": "0.0009154"},
    {"prob_arip_pie": "0.0003802"},
    {"prob_plaga": "3.509e-05"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### C_CV9_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"C_CV9_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_9_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.669"},
    {"Error rate (%)": "63.96"},
    {"Logarithmic loss": "5.837"},
    {"Quadratic loss": "0.9148"},
    {"Spherical payoff": "0.436"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "29.44"},
    {"DiametroNormal_media": "4.232"},
    {"proporcion_pastizal": "1.283"},
    {"proporcion_agricultura": "1.046"},
    {"proporcion_asentamientos": "0.2626"},
    {"proporcion_matorrales": "0.2546"},
    {"proporcion_bosques": "0.2402"},
    {"Gpp_1km_wetstd": "0.09021"},
    {"AlturaFusteLimpio_media": "0.0819"},
    {"PsnNet_1km_drymean": "0.04347"},
    {"AlturaFusteLimpio_desvab": "0.04037"},
    {"prob_hojarasca": "0.03445"},
    {"AlturaTotal_desvest": "0.0303"},
    {"DiametroNormal_desvabs": "0.02514"},
    {"DiametroNormal_desvest": "0.02478"},
    {"DiametroCopa_desvest": "0.02222"},
    {"DiametroCopa_media": "0.01968"},
    {"PsnNet_1km_std": "0.01343"},
    {"ntree_fixed": "0.01334"},
    {"PsnNet_1km_mean": "0.01114"},
    {"PsnNet_1km_wetstd": "0.007998"},
    {"PsnNet_1km_drystd": "0.006418"},
    {"prob_arip_pie": "0.003784"},
    {"Gpp_1km_mean": "0.00165"},
    {"prob_plaga": "0.0004635"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```

##### C_CV10_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2

```javascript 
{"C_CV10_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_10_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.643"},
    {"Error rate (%)": "61.55"},
    {"Logarithmic loss": "5.33"},
    {"Quadratic loss": "0.8812"},
    {"Spherical payoff": "0.4529"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "16.53"},
    {"proporcion_bosques": "0.4036"},
    {"proporcion_pastizal": "0.3429"},
    {"DiametroNormal_media": "0.325"},
    {"proporcion_agricultura": "0.2654"},
    {"proporcion_asentamientos": "0.221"},
    {"AlturaFusteLimpio_media": "0.07995"},
    {"Gpp_1km_wetstd": "0.04703"},
    {"prob_hojarasca": "0.03324"},
    {"AlturaFusteLimpio_desvab": "0.03126"},
    {"PsnNet_1km_drymean": "0.01765"},
    {"AlturaTotal_desvest": "0.01758"},
    {"PsnNet_1km_std": "0.01282"},
    {"DiametroNormal_desvabs": "0.009094"},
    {"DiametroNormal_desvest": "0.008571"},
    {"PsnNet_1km_wetstd": "0.007813"},
    {"DiametroCopa_desvest": "0.004845"},
    {"PsnNet_1km_mean": "0.004611"},
    {"DiametroCopa_media": "0.003313"},
    {"PsnNet_1km_drystd": "0.003169"},
    {"Gpp_1km_mean": "0.002202"},
    {"proporcion_matorrales": "0.001864"},
    {"ntree_fixed": "0.001592"},
    {"prob_arip_pie": "0.0001872"},
    {"prob_plaga": "8.507e-05"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```