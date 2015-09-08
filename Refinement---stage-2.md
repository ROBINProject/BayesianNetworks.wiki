We selected the following BN for further exploration:


|Network| zz_delt_vp Error rate (%)|
|---|---|
|EI_TAN_zvh31_con_medias_EM - boosted_2| 40.26|
|EI_Naive_Step_n10_zvh31_peinada_sin_medias_oct4| 23.54|
|EI_TAN_zvh31_con_medias_EM_boo_1_sin_lat| 27.61|


We shall consider the benefit of using the following variables from INFyS

|Variable|correlation |
|---|---|
|AlturaTotal_media| 0.835|
|AlturaFusteLimpio_media| 0.788|
|DiametroCopa_media| 0.743|
|AlturaTotal_desvest| 0.737|
|DiametroNormal_media| 0.734|
|AlturaFusteLimpio_desvest| 0.729|
|ntree_fixed| 0.725|
|DiametroNormal_desvest| 0.689|
|DiametroCopa_desvest| 0.656|






##### Stage2_TAN_mean_n5_mez1

![Stage2_TAN_mean_n5_mez1](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/Stage2_TAN_mean_n5_mez1.png)

```javascript 
{"Stage2_TAN_mean_n5_mez1":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "bn_train_20150830_sin_NA_Boosted.csv",
"Results": [
    {"Absolute error (rms)": "1.79"},
    {"Error rate (%)": "16.3"},
    {"Logarithmic loss": "0.3813"},
    {"Quadratic loss": "0.2192"},
    {"Spherical payoff": "0.8704"}
      ],
"Variables (variance reduction)": [
    {"ntree_fixed": "0.01755"},
    {"PsnNet_1km_std": "0.005149"},
    {"DiametroCopa_media": "0.009751"},
    {"zvh_31": "0"},
    {"Gpp_1km_mean": "0.03197"},
    {"PsnNet_1km_mean": "0.02423"},
    {"zz_delt_vp": "16.63"},
    {"proporcion_pastizal": "0.04815"},
    {"PsnNet_1km_wetstd": "0.003201"},
    {"prob_plaga": "0.0008831"},
    {"proporcion_agricultura": "0.202"},
    {"Gpp_1km_wetstd": "0.009559"},
    {"latitude": "0"},
    {"dem30_sd1000": "0"},
    {"AlturaTotal_media": "0.0188"},
    {"PsnNet_1km_drystd": "0.001829"},
    {"dem30_mean1000": "0"},
    {"DiametroNormal_desvest": "0.0007127"},
    {"proporcion_matorrales": "0.2685"},
    {"proporcion_asentamientos": "0.3762"},
    {"DiametroNormal_media": "0.008381"},
    {"prob_arip_pie": "0.004293"},
    {"AlturaTotal_desvest": "0.0003413"},
    {"PsnNet_1km_drymean": "0.01737"},
    {"prob_hojarasca": "0.06067"},
    {"proporcion_VegNoMaderosa": "0.003764"},
    {"proporcion_bosques": "1.61"},
    {"DiametroCopa_desvest": "0.002097"}
      ]
 }
}
```


##### Stage2_TAN_mean_n5_mez2


![Stage2_TAN_mean_n5_mez2](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/Stage2_TAN_mean_n5_mez2.png)

```javascript 
{"Stage2_TAN_mean_n5_mez2":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "bn_train_20150830_sin_NA_Boosted.csv",
"Results": [
    {"Absolute error (rms)": "1.833"},
    {"Error rate (%)": "16.88"},
    {"Logarithmic loss": "0.4132"},
    {"Quadratic loss": "0.2296"},
    {"Spherical payoff": "0.8648"}
      ],
"Variables (variance reduction)": [
    {"prob_arip_pie": "0.04725"},
    {"AlturaTotal_media": "0.08494"},
    {"PsnNet_1km_drymean": "0.01793"},
    {"prob_hojarasca": "0.02881"},
    {"DiametroNormal_media": "0.09411"},
    {"ntree_fixed": "0.08058"},
    {"proporcion_pastizal": "1.301"},
    {"zvh_31": "0"},
    {"proporcion_VegNoMaderosa": "0.01255"},
    {"dem30_sd1000": "0"},
    {"DiametroCopa_media": "0.02252"},
    {"Gpp_1km_mean": "0.02574"},
    {"proporcion_bosques": "1.527"},
    {"proporcion_agricultura": "1.485"},
    {"dem30_mean1000": "0"},
    {"PsnNet_1km_mean": "0.01753"},
    {"proporcion_matorrales": "3.624e-05"},
    {"prob_plaga": "0.001544"},
    {"proporcion_asentamientos": "0.5601"},
    {"zz_delt_vp": "19.88"}
      ]
 }
}
```
