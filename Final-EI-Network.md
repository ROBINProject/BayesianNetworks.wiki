After the exploration conducted in Stage 3, we opted by a final model that included the variables found relevant.  We did a new TAN training using the full data available for Mexico.  Then we did some refinement using configurations regarded as sensible by expert judgement and looking for improvement on the correlation between the expected value produced by the network and the "observed" zz_delt_vp" values.  The CPT were further treated by the NETICA option of smoothing them up to degree four.  We also tried to include a link between zvh and zz_delt_vp.  The correlations found are shown in the following table.

|var|cor|
|---|---|
|CV_B_EM |0.7415841|
|CV_B_Scores |0.7452691|
|CV_B_with_extra_ZVH |0.7656262|
|CV_B_to_C |0.7414396|
|CV_C_Scores |0.7414700|
|full_naive_EM |0.5653273|
|full_naive_scores |0.5672241|
|Final with zvh to delt_vp |0.7762057|
|Final |0.7616943|


##### Final_net_Scores

![Final_net_Scores](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/Final_net_Scores.png)

![Final_net_Scores_net](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/Final_net_Scores_net.png)




```javascript 
{"Final_net_Scores":{
"Description": "Poner aquí la descripción del modelo en cuestión",
"Training_data_set": "train70_20150915.csv' referred to these nodes not in Bayes net 'Final_net':",
"Results": [
    {"Absolute error (rms)": "3.247"},
    {"Error rate (%)": "45.25"},
    {"Logarithmic loss": "1.408"},
    {"Quadratic loss": "0.6163"},
    {"Spherical payoff": "0.614"}
      ],
"Variables (variance reduction) on zz_delt_vp": [
    {"zz_delt_vp": "33.09"},
    {"proporcion_agricultura": "4.602"},
    {"proporcion_pastizal": "1.619"},
    {"proporcion_bosques": "0.7444"},
    {"Gpp_1km_wetstd": "0.3434"},
    {"Gpp_1km_mean": "0.3394"},
    {"proporcion_asentamientos": "0.3232"},
    {"prob_hojarasca": "0.2971"},
    {"PsnNet_1km_wetstd": "0.2822"},
    {"PsnNet_1km_mean": "0.2641"},
    {"proporcion_matorrales": "0.2286"},
    {"PsnNet_1km_std": "0.2204"},
    {"ntree_fixed": "0.2132"},
    {"PsnNet_1km_drymean": "0.1431"},
    {"prob_arip_pie": "0.09579"},
    {"PsnNet_1km_drystd": "0.07436"},
    {"DiametroNormal_media": "0.06785"},
    {"DiametroNormal_desvest": "0.04813"},
    {"DiametroCopa_media": "0.0461"},
    {"DiametroCopa_desvest": "0.04406"},
    {"AlturaTotal_desvest": "0.04321"},
    {"AlturaTotal_media": "0.03758"},
    {"AlturaFusteLimpio_media": "0.03015"},
    {"prob_plaga": "0.004571"},
    {"zvh_31": "0"},
    {"dem30_sd1000": "0"},
    {"dem30_mean1000": "0"},
    {"dem30_mean1000": "0"}
      ]
 }
}
```



