We selected network [EI_TAN_zvh31_con_medias_EM - boosted_2](https://github.com/ROBINProject/BayesianNetworks/wiki/Networks-logbook#ei_tan_zvh31_con_medias_em---boosted_2) as the best representation so far of Mexican Ecosystem Integrity. We did a selective elimination of nodes based on conceptual criteria. We also found that latitude was not relevant in this configuration so we eliminated it. This way we produced to further configurations labeled "A", "B" and "C".  To further test the quality of the networks we produce a couple of naive configurations labeled "naiveA" and "naiveB". We then carried out an spatial cross validation of all these networks. Data for these results are in drop box in the folders indicated in the following table.

| Expectation values | Probability by stage|
|---|---|
|CrossValidation_data/Results_exp|CrossValidation_data/Results_bel_vec|


The network configurations and the resulting maps produced by training them with the full conglomerates dataset are shown below. 


### Candidate networks

#### full__naive_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A

![full__naive_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/full__naive_Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_A.png)

![full__naive_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_net.png](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/full__naive_Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_A_net.png)

##### full__naive_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A

```javascript 
{"full__naive_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_20150830_sin_NA_Boosted.csv",
"Results": [
    {"Absolute error (rms)": "5.035"},
    {"Error rate (%)": "70.05"},
    {"Logarithmic loss": "4.223"},
    {"Quadratic loss": "1.095"},
    {"Spherical payoff": "0.3535"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "15.35"},
    {"proporcion_agricultura": "2.16"},
    {"zvh_31": "1.651"},
    {"proporcion_bosques": "1.408"},
    {"prob_arip_pie": "1.212"},
    {"proporcion_pastizal": "1.2"},
    {"proporcion_asentamientos": "1.14"},
    {"prob_hojarasca": "1.116"},
    {"proporcion_matorrales": "0.7991"},
    {"PsnNet_1km_std": "0.6893"},
    {"dem30_mean1000": "0.6545"},
    {"PsnNet_1km_wetstd": "0.5743"},
    {"PsnNet_1km_mean": "0.5374"},
    {"Gpp_1km_mean": "0.4509"},
    {"prob_plaga": "0.4419"},
    {"Gpp_1km_wetstd": "0.4063"},
    {"dem30_sd1000": "0.3907"},
    {"DiametroNormal_media": "0.2654"},
    {"DiametroNormal_desvabs": "0.2642"},
    {"PsnNet_1km_drymean": "0.2638"},
    {"DiametroNormal_desvest": "0.2558"},
    {"AlturaFusteLimpio_desvab": "0.1919"},
    {"PsnNet_1km_drystd": "0.1837"},
    {"AlturaTotal_desvest": "0.1709"},
    {"AlturaFusteLimpio_media": "0.1255"},
    {"AlturaTotal_media": "0.1209"},
    {"ntree_fixed": "0.09222"},
    {"DiametroCopa_media": "0.06268"},
    {"DiametroCopa_desvest": "0.05759"},
    {"DiametroCopa_desvest": "0.05759"}
      ]
 }
}
```


##### naiveA_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A

![naiveA_Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_A](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/naiveA_Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_A.png)

![naiveA_Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_A](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/naiveA_Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_A_net.png)


```javascript 
{"naiveA_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A":{
"Description": "Almost fully NAIVE except for the preconditioning on zz_delt_vp",
"Training_data_set": "train_20150830_sin_NA_Boosted.csv",
"Results": [
    {"Absolute error (rms)": "4.886"},
    {"Error rate (%)": "68.91"},
    {"Logarithmic loss": "3.933"},
    {"Quadratic loss": "1.072"},
    {"Spherical payoff": "0.3658"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "31.56"},
    {"zvh_31": "9.708"},
    {"dem30_mean1000": "7.969"},
    {"PsnNet_1km_std": "7.822"},
    {"PsnNet_1km_wetstd": "7.004"},
    {"prob_plaga": "6.51"},
    {"prob_hojarasca": "6.456"},
    {"dem30_sd1000": "6.454"},
    {"prob_arip_pie": "6.278"},
    {"AlturaFusteLimpio_desvab": "6.247"},
    {"PsnNet_1km_drymean": "5.633"},
    {"Gpp_1km_wetstd": "5.48"},
    {"Gpp_1km_mean": "4.908"},
    {"PsnNet_1km_drystd": "3.931"},
    {"DiametroCopa_media": "3.898"},
    {"DiametroNormal_media": "3.662"},
    {"PsnNet_1km_mean": "3.312"},
    {"AlturaTotal_media": "3.153"},
    {"DiametroCopa_desvest": "2.849"},
    {"DiametroNormal_desvest": "2.737"},
    {"DiametroNormal_desvabs": "2.656"},
    {"AlturaFusteLimpio_media": "2.539"},
    {"ntree_fixed": "2.444"},
    {"AlturaTotal_desvest": "1.971"},
    {"proporcion_pastizal": "1.907"},
    {"proporcion_agricultura": "1.55"},
    {"proporcion_matorrales": "0.5608"},
    {"proporcion_bosques": "0.4866"},
    {"proporcion_asentamientos": "0.2701"},
    {"proporcion_asentamientos": "0.2701"}
      ]
 }
}
```


##### naiveB_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A

![naiveB_Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_A](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/naiveB_Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_A.png)

![naiveB_Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_A](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/naiveB_Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_A_net.png)


```javascript 
{"naiveB_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A":{
"Description": "Semi-NAIVE on three layers, preconditioning of zz_delt_vp and and context variables conditioning the instrumental variables",
"Training_data_set": "train_20150830_sin_NA_Boosted.csv",
"Results": [
    {"Absolute error (rms)": "3.086"},
    {"Error rate (%)": "41.15"},
    {"Logarithmic loss": "1.695"},
    {"Quadratic loss": "0.6148"},
    {"Spherical payoff": "0.6398"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "16.07"},
    {"proporcion_pastizal": "0.5267"},
    {"proporcion_agricultura": "0.5076"},
    {"AlturaFusteLimpio_media": "0.4095"},
    {"DiametroNormal_media": "0.3896"},
    {"DiametroNormal_desvest": "0.3639"},
    {"DiametroCopa_media": "0.344"},
    {"DiametroNormal_desvabs": "0.3318"},
    {"AlturaTotal_desvest": "0.2843"},
    {"AlturaFusteLimpio_desvab": "0.2522"},
    {"AlturaTotal_media": "0.2483"},
    {"proporcion_asentamientos": "0.2194"},
    {"DiametroCopa_desvest": "0.2165"},
    {"proporcion_bosques": "0.2117"},
    {"Gpp_1km_wetstd": "0.1751"},
    {"ntree_fixed": "0.1563"},
    {"PsnNet_1km_drystd": "0.1176"},
    {"PsnNet_1km_std": "0.1155"},
    {"prob_arip_pie": "0.0983"},
    {"PsnNet_1km_wetstd": "0.09487"},
    {"prob_hojarasca": "0.07982"},
    {"PsnNet_1km_mean": "0.07536"},
    {"PsnNet_1km_drymean": "0.0542"},
    {"Gpp_1km_mean": "0.0457"},
    {"prob_plaga": "0.03473"},
    {"proporcion_matorrales": "0.03169"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### Network variant A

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


##### Network variant B


![Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_B](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_B.png)


![Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_B_net](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_B_net.png)

```javascript 
{"Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_B":{
"Description": "Variations from Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2 by deleting links and nodes",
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


##### Network variant C


![Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_C](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_C.png)


![Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_C](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/Stage2_EI_TAN_zvh31_con_medias_EM%20-%20boosted_2_CV_C_net.png)



```javascript 
{"Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_C":{
"Description": "Variations from Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2 by deleting links and nodes",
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

### Network naive_A

##### naiveA_CV1_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveA_CV1_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_1_20150830.csv",
"Results": [
    {"Absolute error (rms)": "4.89"},
    {"Error rate (%)": "71.03"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "1.124"},
    {"Spherical payoff": "0.3372"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "28.77"},
    {"zvh_31": "10.63"},
    {"dem30_mean1000": "9.313"},
    {"PsnNet_1km_wetstd": "9.101"},
    {"PsnNet_1km_std": "8.969"},
    {"prob_hojarasca": "8.928"},
    {"prob_arip_pie": "8.82"},
    {"PsnNet_1km_drymean": "8.658"},
    {"Gpp_1km_wetstd": "8.29"},
    {"Gpp_1km_mean": "8.268"},
    {"prob_plaga": "7.036"},
    {"AlturaFusteLimpio_desvab": "6.785"},
    {"dem30_sd1000": "6.196"},
    {"DiametroCopa_media": "5.666"},
    {"PsnNet_1km_drystd": "5.623"},
    {"DiametroNormal_media": "5.593"},
    {"PsnNet_1km_mean": "5.175"},
    {"DiametroCopa_desvest": "4.429"},
    {"DiametroNormal_desvabs": "3.983"},
    {"AlturaTotal_media": "3.972"},
    {"AlturaFusteLimpio_media": "3.918"},
    {"ntree_fixed": "3.804"},
    {"DiametroNormal_desvest": "3.803"},
    {"AlturaTotal_desvest": "2.887"},
    {"proporcion_pastizal": "1.572"},
    {"proporcion_agricultura": "1.418"},
    {"proporcion_matorrales": "0.4106"},
    {"proporcion_bosques": "0.3803"},
    {"proporcion_asentamientos": "0.2547"},
    {"proporcion_asentamientos": "0.2547"}
      ]
 }
}
```


##### naiveA_CV2_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveA_CV2_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_2_20150830.csv",
"Results": [
    {"Absolute error (rms)": "4.809"},
    {"Error rate (%)": "69.66"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "1.091"},
    {"Spherical payoff": "0.3552"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "31.42"},
    {"zvh_31": "8.214"},
    {"PsnNet_1km_std": "7.762"},
    {"dem30_mean1000": "7.678"},
    {"dem30_sd1000": "6.804"},
    {"PsnNet_1km_wetstd": "6.547"},
    {"prob_plaga": "6.465"},
    {"prob_hojarasca": "6.461"},
    {"AlturaFusteLimpio_desvab": "6.02"},
    {"prob_arip_pie": "5.93"},
    {"Gpp_1km_wetstd": "5.219"},
    {"PsnNet_1km_drystd": "5.143"},
    {"PsnNet_1km_drymean": "5.042"},
    {"PsnNet_1km_mean": "4.779"},
    {"DiametroNormal_desvest": "4.752"},
    {"DiametroNormal_desvabs": "4.552"},
    {"Gpp_1km_mean": "4.217"},
    {"AlturaTotal_media": "4.072"},
    {"DiametroNormal_media": "3.63"},
    {"AlturaFusteLimpio_media": "3.541"},
    {"AlturaTotal_desvest": "2.992"},
    {"DiametroCopa_desvest": "2.835"},
    {"DiametroCopa_media": "2.749"},
    {"ntree_fixed": "2.604"},
    {"proporcion_pastizal": "1.964"},
    {"proporcion_agricultura": "1.468"},
    {"proporcion_matorrales": "0.5234"},
    {"proporcion_bosques": "0.4501"},
    {"proporcion_asentamientos": "0.2485"},
    {"proporcion_asentamientos": "0.2485"}
      ]
 }
}
```


##### naiveA_CV3_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveA_CV3_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_3_20150830.csv",
"Results": [
    {"Absolute error (rms)": "4.852"},
    {"Error rate (%)": "69.17"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "1.091"},
    {"Spherical payoff": "0.3584"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "32.26"},
    {"zvh_31": "9.565"},
    {"dem30_mean1000": "8.59"},
    {"PsnNet_1km_std": "8.335"},
    {"PsnNet_1km_wetstd": "7.516"},
    {"dem30_sd1000": "7.099"},
    {"prob_plaga": "7.095"},
    {"prob_hojarasca": "6.813"},
    {"AlturaFusteLimpio_desvab": "6.61"},
    {"prob_arip_pie": "6.433"},
    {"PsnNet_1km_drymean": "6.148"},
    {"Gpp_1km_wetstd": "5.822"},
    {"Gpp_1km_mean": "5.211"},
    {"DiametroNormal_media": "4.332"},
    {"PsnNet_1km_drystd": "4.14"},
    {"PsnNet_1km_mean": "3.606"},
    {"DiametroCopa_desvest": "3.394"},
    {"DiametroNormal_desvest": "3.241"},
    {"AlturaTotal_media": "3.158"},
    {"DiametroNormal_desvabs": "3.149"},
    {"DiametroCopa_media": "3.089"},
    {"AlturaFusteLimpio_media": "3.024"},
    {"ntree_fixed": "3.007"},
    {"AlturaTotal_desvest": "2.385"},
    {"proporcion_pastizal": "1.946"},
    {"proporcion_agricultura": "1.541"},
    {"proporcion_matorrales": "0.5739"},
    {"proporcion_bosques": "0.4834"},
    {"proporcion_asentamientos": "0.2753"},
    {"proporcion_asentamientos": "0.2753"}
      ]
 }
}
```


##### naiveA_CV4_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveA_CV4_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_4_20150830.csv",
"Results": [
    {"Absolute error (rms)": "5.011"},
    {"Error rate (%)": "71.23"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "1.117"},
    {"Spherical payoff": "0.3426"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "31.75"},
    {"zvh_31": "9.837"},
    {"dem30_mean1000": "8.105"},
    {"PsnNet_1km_std": "7.874"},
    {"PsnNet_1km_wetstd": "7.019"},
    {"prob_plaga": "6.648"},
    {"dem30_sd1000": "6.547"},
    {"prob_hojarasca": "6.442"},
    {"prob_arip_pie": "6.441"},
    {"AlturaFusteLimpio_desvab": "6.344"},
    {"PsnNet_1km_drymean": "5.633"},
    {"Gpp_1km_wetstd": "5.558"},
    {"Gpp_1km_mean": "5.016"},
    {"PsnNet_1km_drystd": "4.018"},
    {"DiametroCopa_media": "3.967"},
    {"DiametroNormal_media": "3.822"},
    {"PsnNet_1km_mean": "3.389"},
    {"AlturaTotal_media": "3.193"},
    {"DiametroCopa_desvest": "2.913"},
    {"DiametroNormal_desvest": "2.848"},
    {"DiametroNormal_desvabs": "2.731"},
    {"AlturaFusteLimpio_media": "2.584"},
    {"ntree_fixed": "2.47"},
    {"AlturaTotal_desvest": "1.995"},
    {"proporcion_pastizal": "1.763"},
    {"proporcion_agricultura": "1.675"},
    {"proporcion_matorrales": "0.4999"},
    {"proporcion_bosques": "0.3816"},
    {"proporcion_asentamientos": "0.2535"},
    {"proporcion_asentamientos": "0.2535"}
      ]
 }
}
```


##### naiveA_CV5_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveA_CV5_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_5_20150830.csv",
"Results": [
    {"Absolute error (rms)": "4.88"},
    {"Error rate (%)": "70.59"},
    {"Logarithmic loss": "4.171"},
    {"Quadratic loss": "1.087"},
    {"Spherical payoff": "0.351"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "31.92"},
    {"zvh_31": "9.487"},
    {"dem30_mean1000": "8.493"},
    {"PsnNet_1km_std": "8.279"},
    {"PsnNet_1km_wetstd": "7.473"},
    {"dem30_sd1000": "7.097"},
    {"prob_plaga": "7.079"},
    {"AlturaFusteLimpio_desvab": "6.829"},
    {"prob_hojarasca": "6.785"},
    {"prob_arip_pie": "6.574"},
    {"PsnNet_1km_drymean": "6.051"},
    {"Gpp_1km_wetstd": "5.962"},
    {"Gpp_1km_mean": "5.388"},
    {"DiametroNormal_media": "4.422"},
    {"PsnNet_1km_drystd": "4.365"},
    {"PsnNet_1km_mean": "3.681"},
    {"DiametroCopa_desvest": "3.533"},
    {"DiametroNormal_desvest": "3.397"},
    {"AlturaTotal_media": "3.386"},
    {"DiametroNormal_desvabs": "3.262"},
    {"DiametroCopa_media": "3.124"},
    {"ntree_fixed": "3.05"},
    {"AlturaFusteLimpio_media": "3.026"},
    {"proporcion_pastizal": "2.451"},
    {"AlturaTotal_desvest": "2.4"},
    {"proporcion_agricultura": "1.933"},
    {"proporcion_bosques": "0.8707"},
    {"proporcion_matorrales": "0.8268"},
    {"proporcion_asentamientos": "0.2637"},
    {"proporcion_asentamientos": "0.2637"}
      ]
 }
}
```


##### naiveA_CV6_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveA_CV6_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_6_20150830.csv",
"Results": [
    {"Absolute error (rms)": "4.667"},
    {"Error rate (%)": "68.17"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "1.061"},
    {"Spherical payoff": "0.3678"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "31.96"},
    {"zvh_31": "8.449"},
    {"dem30_sd1000": "7.934"},
    {"dem30_mean1000": "7.008"},
    {"prob_arip_pie": "5.711"},
    {"PsnNet_1km_wetstd": "5.577"},
    {"prob_hojarasca": "5.231"},
    {"PsnNet_1km_std": "5.088"},
    {"prob_plaga": "5.025"},
    {"AlturaFusteLimpio_desvab": "4.988"},
    {"DiametroNormal_media": "3.911"},
    {"ntree_fixed": "3.892"},
    {"Gpp_1km_wetstd": "3.733"},
    {"proporcion_pastizal": "3.502"},
    {"DiametroCopa_media": "3.474"},
    {"DiametroNormal_desvest": "3.322"},
    {"PsnNet_1km_drymean": "3.292"},
    {"DiametroNormal_desvabs": "3.239"},
    {"AlturaTotal_media": "3.105"},
    {"AlturaFusteLimpio_media": "3.034"},
    {"DiametroCopa_desvest": "2.934"},
    {"proporcion_agricultura": "2.775"},
    {"Gpp_1km_mean": "2.617"},
    {"PsnNet_1km_drystd": "2.384"},
    {"AlturaTotal_desvest": "2.301"},
    {"PsnNet_1km_mean": "1.783"},
    {"proporcion_bosques": "1.512"},
    {"proporcion_matorrales": "1.303"},
    {"proporcion_asentamientos": "0.2884"},
    {"proporcion_asentamientos": "0.2884"}
      ]
 }
}
```


##### naiveA_CV7_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveA_CV7_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_7_20150830.csv",
"Results": [
    {"Absolute error (rms)": "4.744"},
    {"Error rate (%)": "68.87"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "1.071"},
    {"Spherical payoff": "0.367"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "31.1"},
    {"zvh_31": "7.666"},
    {"dem30_mean1000": "6.445"},
    {"dem30_sd1000": "6.207"},
    {"prob_arip_pie": "5.188"},
    {"prob_hojarasca": "4.522"},
    {"PsnNet_1km_wetstd": "4.417"},
    {"PsnNet_1km_std": "4.319"},
    {"prob_plaga": "4.192"},
    {"AlturaFusteLimpio_desvab": "3.725"},
    {"DiametroNormal_media": "2.991"},
    {"ntree_fixed": "2.911"},
    {"Gpp_1km_wetstd": "2.87"},
    {"PsnNet_1km_drymean": "2.737"},
    {"DiametroCopa_media": "2.597"},
    {"DiametroNormal_desvest": "2.47"},
    {"DiametroNormal_desvabs": "2.356"},
    {"DiametroCopa_desvest": "2.102"},
    {"AlturaFusteLimpio_media": "2.061"},
    {"AlturaTotal_media": "2.056"},
    {"PsnNet_1km_drystd": "1.951"},
    {"proporcion_pastizal": "1.915"},
    {"Gpp_1km_mean": "1.86"},
    {"AlturaTotal_desvest": "1.612"},
    {"proporcion_agricultura": "1.601"},
    {"PsnNet_1km_mean": "1.32"},
    {"proporcion_matorrales": "0.608"},
    {"proporcion_bosques": "0.4752"},
    {"proporcion_asentamientos": "0.2989"},
    {"proporcion_asentamientos": "0.2989"}
      ]
 }
}
```


##### naiveA_CV8_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveA_CV8_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_8_20150830.csv",
"Results": [
    {"Absolute error (rms)": "4.811"},
    {"Error rate (%)": "72.47"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "1.119"},
    {"Spherical payoff": "0.337"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "17.13"},
    {"zvh_31": "2.78"},
    {"prob_arip_pie": "1.997"},
    {"prob_hojarasca": "1.226"},
    {"dem30_mean1000": "1.124"},
    {"proporcion_bosques": "1.074"},
    {"dem30_sd1000": "0.7104"},
    {"PsnNet_1km_drystd": "0.709"},
    {"prob_plaga": "0.6879"},
    {"PsnNet_1km_std": "0.5734"},
    {"PsnNet_1km_wetstd": "0.5588"},
    {"PsnNet_1km_drymean": "0.4141"},
    {"PsnNet_1km_mean": "0.394"},
    {"DiametroNormal_media": "0.3772"},
    {"DiametroNormal_desvabs": "0.3315"},
    {"DiametroNormal_desvest": "0.3108"},
    {"AlturaFusteLimpio_desvab": "0.2714"},
    {"DiametroCopa_media": "0.257"},
    {"ntree_fixed": "0.2567"},
    {"AlturaTotal_media": "0.25"},
    {"AlturaTotal_desvest": "0.2403"},
    {"DiametroCopa_desvest": "0.2226"},
    {"proporcion_asentamientos": "0.1973"},
    {"Gpp_1km_wetstd": "0.195"},
    {"AlturaFusteLimpio_media": "0.186"},
    {"Gpp_1km_mean": "0.1504"},
    {"proporcion_matorrales": "0.1407"},
    {"proporcion_agricultura": "0.06504"},
    {"proporcion_pastizal": "0.02055"},
    {"proporcion_pastizal": "0.02055"}
      ]
 }
}
```


##### naiveA_CV9_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveA_CV9_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_9_20150830.csv",
"Results": [
    {"Absolute error (rms)": "4.757"},
    {"Error rate (%)": "70.5"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "1.104"},
    {"Spherical payoff": "0.3477"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "31.19"},
    {"zvh_31": "9.103"},
    {"dem30_mean1000": "8.047"},
    {"PsnNet_1km_std": "8.006"},
    {"PsnNet_1km_wetstd": "7.062"},
    {"dem30_sd1000": "6.568"},
    {"prob_hojarasca": "6.526"},
    {"AlturaFusteLimpio_desvab": "6.484"},
    {"prob_plaga": "6.436"},
    {"prob_arip_pie": "6.368"},
    {"PsnNet_1km_drymean": "5.668"},
    {"Gpp_1km_wetstd": "5.526"},
    {"Gpp_1km_mean": "4.973"},
    {"DiametroNormal_media": "4.024"},
    {"PsnNet_1km_drystd": "3.989"},
    {"PsnNet_1km_mean": "3.303"},
    {"DiametroCopa_desvest": "3.227"},
    {"AlturaTotal_media": "3.007"},
    {"DiametroNormal_desvest": "2.975"},
    {"DiametroNormal_desvabs": "2.95"},
    {"DiametroCopa_media": "2.866"},
    {"AlturaFusteLimpio_media": "2.737"},
    {"ntree_fixed": "2.686"},
    {"AlturaTotal_desvest": "2.104"},
    {"proporcion_pastizal": "1.792"},
    {"proporcion_agricultura": "1.643"},
    {"proporcion_matorrales": "0.5837"},
    {"proporcion_bosques": "0.5327"},
    {"proporcion_asentamientos": "0.2779"},
    {"proporcion_asentamientos": "0.2779"}
      ]
 }
}
```


##### naiveA_CV10_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveA_CV10_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_10_20150830.csv",
"Results": [
    {"Absolute error (rms)": "4.998"},
    {"Error rate (%)": "70.77"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "1.103"},
    {"Spherical payoff": "0.3468"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "26.42"},
    {"zvh_31": "6.358"},
    {"dem30_mean1000": "4.581"},
    {"prob_arip_pie": "4.082"},
    {"dem30_sd1000": "3.838"},
    {"prob_hojarasca": "3.741"},
    {"PsnNet_1km_std": "3.574"},
    {"PsnNet_1km_wetstd": "3.486"},
    {"prob_plaga": "3.097"},
    {"AlturaFusteLimpio_desvab": "2.689"},
    {"Gpp_1km_wetstd": "2.3"},
    {"PsnNet_1km_drymean": "2.213"},
    {"Gpp_1km_mean": "1.91"},
    {"DiametroNormal_media": "1.755"},
    {"DiametroCopa_media": "1.71"},
    {"PsnNet_1km_drystd": "1.637"},
    {"ntree_fixed": "1.636"},
    {"DiametroNormal_desvest": "1.434"},
    {"DiametroNormal_desvabs": "1.332"},
    {"AlturaTotal_media": "1.273"},
    {"AlturaFusteLimpio_media": "1.239"},
    {"proporcion_pastizal": "1.21"},
    {"DiametroCopa_desvest": "1.176"},
    {"PsnNet_1km_mean": "1.168"},
    {"proporcion_agricultura": "0.9165"},
    {"AlturaTotal_desvest": "0.9128"},
    {"proporcion_asentamientos": "0.2621"},
    {"proporcion_matorrales": "0.2337"},
    {"proporcion_bosques": "0.2127"},
    {"proporcion_bosques": "0.2127"}
      ]
 }
}
```


### Network naive_B


##### naiveB_CV1_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveB_CV1_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_1_20150830.csv",
"Results": [
    {"Absolute error (rms)": "4.03"},
    {"Error rate (%)": "63.1"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "1.012"},
    {"Spherical payoff": "0.4135"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "20.06"},
    {"proporcion_pastizal": "1.019"},
    {"proporcion_agricultura": "0.9561"},
    {"DiametroNormal_media": "0.422"},
    {"AlturaFusteLimpio_media": "0.3546"},
    {"DiametroNormal_desvest": "0.3003"},
    {"proporcion_asentamientos": "0.2916"},
    {"DiametroCopa_media": "0.2846"},
    {"DiametroCopa_desvest": "0.277"},
    {"Gpp_1km_wetstd": "0.2456"},
    {"DiametroNormal_desvabs": "0.2378"},
    {"ntree_fixed": "0.2185"},
    {"AlturaTotal_media": "0.2074"},
    {"proporcion_bosques": "0.2039"},
    {"proporcion_matorrales": "0.1966"},
    {"AlturaTotal_desvest": "0.1919"},
    {"AlturaFusteLimpio_desvab": "0.1491"},
    {"PsnNet_1km_drystd": "0.1265"},
    {"PsnNet_1km_drymean": "0.108"},
    {"PsnNet_1km_std": "0.1047"},
    {"PsnNet_1km_wetstd": "0.09474"},
    {"PsnNet_1km_mean": "0.09128"},
    {"prob_arip_pie": "0.08802"},
    {"prob_hojarasca": "0.07756"},
    {"Gpp_1km_mean": "0.06365"},
    {"prob_plaga": "0.04071"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### naiveB_CV2_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveB_CV2_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_2_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.851"},
    {"Error rate (%)": "63.72"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "1.003"},
    {"Spherical payoff": "0.414"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "15.99"},
    {"proporcion_pastizal": "0.5795"},
    {"proporcion_agricultura": "0.4845"},
    {"AlturaFusteLimpio_media": "0.3926"},
    {"DiametroNormal_media": "0.3507"},
    {"DiametroNormal_desvest": "0.3367"},
    {"DiametroNormal_desvabs": "0.315"},
    {"DiametroCopa_media": "0.3066"},
    {"AlturaTotal_desvest": "0.2762"},
    {"proporcion_bosques": "0.237"},
    {"AlturaTotal_media": "0.2317"},
    {"AlturaFusteLimpio_desvab": "0.2227"},
    {"DiametroCopa_desvest": "0.2073"},
    {"proporcion_asentamientos": "0.2006"},
    {"Gpp_1km_wetstd": "0.1789"},
    {"ntree_fixed": "0.168"},
    {"PsnNet_1km_std": "0.127"},
    {"PsnNet_1km_drystd": "0.1085"},
    {"PsnNet_1km_wetstd": "0.09749"},
    {"prob_hojarasca": "0.08378"},
    {"prob_arip_pie": "0.08125"},
    {"PsnNet_1km_mean": "0.06693"},
    {"PsnNet_1km_drymean": "0.0511"},
    {"Gpp_1km_mean": "0.0486"},
    {"prob_plaga": "0.0399"},
    {"proporcion_matorrales": "0.0294"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### naiveB_CV3_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveB_CV3_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_3_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.896"},
    {"Error rate (%)": "62.7"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "0.9994"},
    {"Spherical payoff": "0.4189"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "16.58"},
    {"AlturaFusteLimpio_media": "0.4155"},
    {"proporcion_pastizal": "0.3887"},
    {"DiametroNormal_media": "0.3816"},
    {"proporcion_agricultura": "0.3724"},
    {"DiametroNormal_desvest": "0.3716"},
    {"DiametroNormal_desvabs": "0.3376"},
    {"DiametroCopa_media": "0.3253"},
    {"proporcion_bosques": "0.2962"},
    {"AlturaTotal_desvest": "0.2492"},
    {"AlturaFusteLimpio_desvab": "0.232"},
    {"AlturaTotal_media": "0.2252"},
    {"proporcion_asentamientos": "0.2098"},
    {"DiametroCopa_desvest": "0.1971"},
    {"Gpp_1km_wetstd": "0.1828"},
    {"ntree_fixed": "0.1416"},
    {"PsnNet_1km_std": "0.1336"},
    {"PsnNet_1km_drystd": "0.1327"},
    {"PsnNet_1km_wetstd": "0.118"},
    {"prob_arip_pie": "0.09856"},
    {"PsnNet_1km_mean": "0.09531"},
    {"prob_hojarasca": "0.06745"},
    {"PsnNet_1km_drymean": "0.06492"},
    {"Gpp_1km_mean": "0.06422"},
    {"prob_plaga": "0.04621"},
    {"proporcion_matorrales": "0.007707"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### naiveB_CV4_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveB_CV4_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_4_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.794"},
    {"Error rate (%)": "63.42"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "1.001"},
    {"Spherical payoff": "0.4152"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "26.34"},
    {"proporcion_pastizal": "1.769"},
    {"proporcion_agricultura": "1.73"},
    {"DiametroNormal_desvabs": "0.7837"},
    {"DiametroNormal_media": "0.7799"},
    {"DiametroNormal_desvest": "0.7645"},
    {"AlturaFusteLimpio_media": "0.7435"},
    {"DiametroCopa_media": "0.6553"},
    {"AlturaTotal_media": "0.5953"},
    {"AlturaFusteLimpio_desvab": "0.5651"},
    {"AlturaTotal_desvest": "0.5336"},
    {"DiametroCopa_desvest": "0.5238"},
    {"proporcion_matorrales": "0.5197"},
    {"ntree_fixed": "0.4898"},
    {"proporcion_bosques": "0.3738"},
    {"Gpp_1km_wetstd": "0.3099"},
    {"proporcion_asentamientos": "0.2683"},
    {"PsnNet_1km_drystd": "0.2652"},
    {"PsnNet_1km_std": "0.2423"},
    {"PsnNet_1km_wetstd": "0.208"},
    {"PsnNet_1km_mean": "0.1694"},
    {"Gpp_1km_mean": "0.1547"},
    {"PsnNet_1km_drymean": "0.1451"},
    {"prob_arip_pie": "0.1122"},
    {"prob_hojarasca": "0.1088"},
    {"prob_plaga": "0.08616"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### naiveB_CV5_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveB_CV5_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_5_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.83"},
    {"Error rate (%)": "62.58"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "0.9874"},
    {"Spherical payoff": "0.4232"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "18.12"},
    {"proporcion_pastizal": "0.7725"},
    {"proporcion_agricultura": "0.6821"},
    {"AlturaFusteLimpio_media": "0.3742"},
    {"DiametroNormal_desvabs": "0.355"},
    {"DiametroCopa_media": "0.3407"},
    {"DiametroNormal_desvest": "0.324"},
    {"DiametroNormal_media": "0.3134"},
    {"AlturaTotal_desvest": "0.3055"},
    {"proporcion_asentamientos": "0.2947"},
    {"AlturaFusteLimpio_desvab": "0.2834"},
    {"AlturaTotal_media": "0.2654"},
    {"proporcion_bosques": "0.1837"},
    {"ntree_fixed": "0.1751"},
    {"DiametroCopa_desvest": "0.166"},
    {"Gpp_1km_wetstd": "0.1624"},
    {"prob_arip_pie": "0.1156"},
    {"proporcion_matorrales": "0.115"},
    {"PsnNet_1km_drystd": "0.102"},
    {"PsnNet_1km_std": "0.1002"},
    {"PsnNet_1km_wetstd": "0.08768"},
    {"prob_hojarasca": "0.08058"},
    {"PsnNet_1km_mean": "0.04301"},
    {"PsnNet_1km_drymean": "0.04157"},
    {"Gpp_1km_mean": "0.03803"},
    {"prob_plaga": "0.01954"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### naiveB_CV6_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveB_CV6_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_6_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.987"},
    {"Error rate (%)": "61.65"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "0.9772"},
    {"Spherical payoff": "0.4304"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "15.31"},
    {"proporcion_pastizal": "0.853"},
    {"proporcion_agricultura": "0.7184"},
    {"AlturaFusteLimpio_media": "0.3719"},
    {"DiametroNormal_media": "0.3109"},
    {"DiametroCopa_media": "0.3084"},
    {"DiametroNormal_desvest": "0.3029"},
    {"DiametroNormal_desvabs": "0.2798"},
    {"proporcion_asentamientos": "0.2516"},
    {"AlturaTotal_desvest": "0.2278"},
    {"AlturaFusteLimpio_desvab": "0.2195"},
    {"AlturaTotal_media": "0.2004"},
    {"DiametroCopa_desvest": "0.18"},
    {"proporcion_bosques": "0.1634"},
    {"Gpp_1km_wetstd": "0.1421"},
    {"ntree_fixed": "0.1336"},
    {"proporcion_matorrales": "0.1022"},
    {"PsnNet_1km_std": "0.09046"},
    {"PsnNet_1km_drystd": "0.08679"},
    {"PsnNet_1km_wetstd": "0.07917"},
    {"prob_arip_pie": "0.07547"},
    {"prob_hojarasca": "0.068"},
    {"PsnNet_1km_mean": "0.06484"},
    {"PsnNet_1km_drymean": "0.0498"},
    {"Gpp_1km_mean": "0.03488"},
    {"prob_plaga": "0.02723"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### naiveB_CV7_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveB_CV7_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_7_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.951"},
    {"Error rate (%)": "62.07"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "0.9924"},
    {"Spherical payoff": "0.4247"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "16.34"},
    {"AlturaFusteLimpio_media": "0.4701"},
    {"DiametroNormal_desvest": "0.457"},
    {"DiametroNormal_media": "0.4334"},
    {"proporcion_agricultura": "0.4334"},
    {"DiametroNormal_desvabs": "0.4165"},
    {"proporcion_pastizal": "0.4145"},
    {"DiametroCopa_media": "0.3339"},
    {"AlturaTotal_desvest": "0.3164"},
    {"AlturaTotal_media": "0.3058"},
    {"DiametroCopa_desvest": "0.2762"},
    {"AlturaFusteLimpio_desvab": "0.2742"},
    {"proporcion_bosques": "0.2366"},
    {"proporcion_asentamientos": "0.2158"},
    {"ntree_fixed": "0.1818"},
    {"Gpp_1km_wetstd": "0.1668"},
    {"PsnNet_1km_std": "0.1513"},
    {"PsnNet_1km_drystd": "0.1388"},
    {"PsnNet_1km_wetstd": "0.132"},
    {"PsnNet_1km_mean": "0.1056"},
    {"prob_arip_pie": "0.09123"},
    {"prob_hojarasca": "0.08405"},
    {"PsnNet_1km_drymean": "0.08168"},
    {"Gpp_1km_mean": "0.06858"},
    {"prob_plaga": "0.03673"},
    {"proporcion_matorrales": "0.012"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### naiveB_CV8_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveB_CV8_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_8_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.967"},
    {"Error rate (%)": "63.56"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "1.005"},
    {"Spherical payoff": "0.4118"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "24.13"},
    {"AlturaTotal_media": "0.7112"},
    {"DiametroNormal_desvabs": "0.6646"},
    {"DiametroNormal_media": "0.6422"},
    {"AlturaFusteLimpio_media": "0.6335"},
    {"DiametroNormal_desvest": "0.572"},
    {"DiametroCopa_media": "0.5711"},
    {"DiametroCopa_desvest": "0.5"},
    {"AlturaTotal_desvest": "0.4934"},
    {"AlturaFusteLimpio_desvab": "0.4372"},
    {"ntree_fixed": "0.3903"},
    {"proporcion_bosques": "0.3858"},
    {"proporcion_agricultura": "0.3702"},
    {"proporcion_pastizal": "0.3425"},
    {"Gpp_1km_wetstd": "0.3214"},
    {"proporcion_asentamientos": "0.3118"},
    {"PsnNet_1km_drystd": "0.2691"},
    {"prob_arip_pie": "0.263"},
    {"PsnNet_1km_std": "0.2534"},
    {"PsnNet_1km_wetstd": "0.2526"},
    {"prob_hojarasca": "0.236"},
    {"PsnNet_1km_drymean": "0.2019"},
    {"PsnNet_1km_mean": "0.1762"},
    {"Gpp_1km_mean": "0.1331"},
    {"prob_plaga": "0.1258"},
    {"proporcion_matorrales": "0.01231"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### naiveB_CV9_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveB_CV9_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_9_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.998"},
    {"Error rate (%)": "64.05"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "1.028"},
    {"Spherical payoff": "0.4028"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "15.81"},
    {"proporcion_agricultura": "0.5839"},
    {"proporcion_pastizal": "0.4788"},
    {"DiametroNormal_media": "0.3923"},
    {"AlturaFusteLimpio_media": "0.3923"},
    {"DiametroCopa_media": "0.3583"},
    {"DiametroNormal_desvest": "0.3572"},
    {"DiametroNormal_desvabs": "0.3302"},
    {"AlturaTotal_desvest": "0.2974"},
    {"AlturaTotal_media": "0.2471"},
    {"AlturaFusteLimpio_desvab": "0.2347"},
    {"proporcion_asentamientos": "0.2254"},
    {"DiametroCopa_desvest": "0.2157"},
    {"proporcion_bosques": "0.2023"},
    {"Gpp_1km_wetstd": "0.1845"},
    {"ntree_fixed": "0.1644"},
    {"PsnNet_1km_drystd": "0.1313"},
    {"PsnNet_1km_std": "0.1214"},
    {"prob_arip_pie": "0.09396"},
    {"prob_hojarasca": "0.0899"},
    {"PsnNet_1km_wetstd": "0.08816"},
    {"PsnNet_1km_mean": "0.07857"},
    {"PsnNet_1km_drymean": "0.05122"},
    {"Gpp_1km_mean": "0.04452"},
    {"proporcion_matorrales": "0.04174"},
    {"prob_plaga": "0.03376"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```


##### naiveB_CV10_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA

```javascript 
{"naiveB_CV10_Stage2_EI_TAN_zvh31_con_medias_EM - boosted_2_CV_A_naiveA":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train_10_20150830.csv",
"Results": [
    {"Absolute error (rms)": "3.93"},
    {"Error rate (%)": "61.41"},
    {"Logarithmic loss": "INFINITY"},
    {"Quadratic loss": "0.9679"},
    {"Spherical payoff": "0.4323"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "30.45"},
    {"proporcion_pastizal": "1.873"},
    {"DiametroNormal_media": "1.43"},
    {"proporcion_agricultura": "1.378"},
    {"DiametroNormal_desvest": "1.304"},
    {"DiametroNormal_desvabs": "1.235"},
    {"AlturaTotal_desvest": "1.215"},
    {"DiametroCopa_desvest": "1.208"},
    {"DiametroCopa_media": "1.186"},
    {"AlturaFusteLimpio_media": "1.11"},
    {"AlturaTotal_media": "1.089"},
    {"AlturaFusteLimpio_desvab": "0.9036"},
    {"ntree_fixed": "0.6195"},
    {"proporcion_matorrales": "0.5747"},
    {"proporcion_bosques": "0.4604"},
    {"PsnNet_1km_drystd": "0.3796"},
    {"PsnNet_1km_wetstd": "0.3405"},
    {"PsnNet_1km_std": "0.3119"},
    {"proporcion_asentamientos": "0.308"},
    {"PsnNet_1km_mean": "0.2635"},
    {"prob_hojarasca": "0.2486"},
    {"Gpp_1km_wetstd": "0.2125"},
    {"prob_arip_pie": "0.209"},
    {"PsnNet_1km_drymean": "0.1955"},
    {"prob_plaga": "0.1595"},
    {"Gpp_1km_mean": "0.1358"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```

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