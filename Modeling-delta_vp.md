The following bayesian networks are based on previous Bayesian networks fitted with Netica, the difference is that the conditional probability table for the node zz_dellta_vp is modified through a local model. 

## CV_B_from stage_2_with_zvh_to_delt_vp

The conditional probability table for the node delta_vp is made of 1840625 distinct parameters, these were estimated in Netica using a Bayesian method based on the counts on each of the 1840625 cells, some of the cells have very few observations leading to some noisy estimations, and therefore proneness to inconsistencies in the inference. Therefore, we tried an alternative estimation procedure that requires fewer parameters, in particular we fitted a regularized logistic multinomial model. 

#### Data preparation
There are 3 unobserved levels in the node zvh_31, however, these are considered in the Bayesian Network; thus, in order to have an estimation for the model we created *dummy* observations by taking a sample of size 10 of observations from a *similar* class, for example, there were no observations in the class *Desierto alvar [Cálido - Muy Lluvioso]*, so we sampled 10 observations from *Desierto alvar [Templado - Muy Lluvioso]* and labeled them as the former.

Fitting the model with 70% of the data was too slow, thus we used a sample from the training set of size 46000 (only 3% of the original training sample), when selecting the sample we made sure we had observations in all levels of delta_vp and zvh_31.

#### Model
The model we set up includes some interactions: 

	zz_delta_vp = proporcion_asentamientos + proporcion_agricultura + 
		proporcion_bosques + proporcion_matorrales + proporcion_pastizal + zvh_31 +
    	I(zvh_31 : proporcion_agricultura) + I(zvh_31 : proporcion_bosques) +
    	I(zvh_31 : proporcion_pastizal) + I(zvh_31 : proporcion_matorrales) + e

in the formula above *I(a : b)* represents an interaction between variables *a* and 
*b*, *e* is the error term.

For the model fitting we used the regularized regression method of elasticnet.

#### Map

![Map](https://dl.dropboxusercontent.com/u/1351973/conabio/estimaciones_con_zvh.png)

```javascript 
{"CV_B_from_stage_2_with_zvh_to_delt_vp_modelo":{
"Description **no cambio**": 
"Structure: TAN modified."  
"Nodes: discretized to 10 states."  
"Context conditions: Holdridge Live Zones with 31 classes, Mean and standard deviation of elevation"  
"In case of chains of nodes, only the context's nodes were linked to the first nodes in the chain"  
"Some nodes were deleted"  
"Training_data_set": "bn_train_20150830_sin_NA_Boosted.csv",
"Results": [
    {"Absolute error (rms)": "3."},
    {"Error rate (%)": "45.61"},
    {"Logarithmic loss": "1.414"},
    {"Quadratic loss": "0.6121"},
    {"Spherical payoff": "0.6102"}
      ],
"Variables (variance reduction)": [
    {"ntree_fixed": "0.3752"},
    {"PsnNet_1km_std": "0.479"},
    {"DiametroNormal_desvabs": "0.3691"},
    {"zvh_31": "0.8994"},
    {"Gpp_1km_mean": "0.446"},
    {"PsnNet_1km_mean": "0.4242"},
    {"zz_delt_vp": "26.97"},
    {"proporcion_pastizal": "0.5448"},
    {"PsnNet_1km_wetstd": "0.3826"},
    {"prob_plaga": "0.0432"},
    {"proporcion_agricultura": "4.208"},
    {"Gpp_1km_wetstd": "0.6595"},
    {"dem30_sd1000": "0"},
    {"PsnNet_1km_drystd": "0.352"},
    {"DiametroCopa_media": "0.2982"},
    {"dem30_mean1000": "0"},
    {"DiametroNormal_desvest": "0.3563"},
    {"AlturaFusteLimpio_desvab": "0.5093"},
    {"proporcion_matorrales": "0.5181"},
    {"proporcion_asentamientos": "0.5951"},
    {"prob_arip_pie": "0.2513"},
    {"AlturaTotal_desvest": "0.4391"},
    {"PsnNet_1km_drymean": "0.5431"},
    {"prob_hojarasca": "0.9134"},
    {"AlturaFusteLimpio_media": "0.6049"},
    {"proporcion_bosques": "0.4817"},
    {"DiametroCopa_desvest": "0.3213"}
      ]
 }
}
```

The results above were computed using the test sample made of 30% of the data; when comparing with the original net (before modeling the node zz_delt_vp) we see that the performance is slightly worse; the rms increases from 3.24 to 3.29, and the error rates goes from 45.16% to 45.61%. One must take into account that the current model was fitted using only a small proportion of the sampled used for the original net, we used only 3% of the training sample. 
Finally, correlation between test sample and estimations (based on expected class) is 0.757 for this net, compared to 0.766 in the original net.

## CV_B_from_stage_2

In this model, the number of parameters involved in the node zz_delt_vp reduces to 59375; nevertheless, we explore the alternative of fitting a local model.

#### Model
We tried a very simple model, perhaps there is need of some interactions:

    zz_delta_vp = proporcion_asentamientos + proporcion_agricultura + 
        proporcion_bosques + proporcion_matorrales + proporcion_pastizal + e

#### Map

![Map](https://dl.dropboxusercontent.com/u/1351973/conabio/estimaciones_sin_zvh.png)

```javascript 
{"CV_B_from_stage_2_EM_modelo":{
"Description **no cambio**": 
"Structure: TAN modified."  
"Nodes: discretized to 10 states."  
"Context conditions: Holdridge Live Zones with 31 classes, Mean and standard deviation of elevation"  
"In case of chains of nodes, only the context's nodes were linked to the first nodes in the chain"  
"Some nodes were deleted"  
"Training_data_set": "bn_train_20150830_sin_NA_Boosted.csv",
"Results": [
    {"Absolute error (rms)": "3.5"},
    {"Error rate (%)": "49.95"},
    {"Logarithmic loss": "1.597"},
    {"Quadratic loss": "0.6559"},
    {"Spherical payoff": "0.5768"}
      ],
"Variables (variance reduction)": [
    {"ntree_fixed": "0.005471"},
    {"PsnNet_1km_std": "0.05406"},
    {"DiametroNormal_desvabs": "0.01482"},
    {"zvh_31": "0"},
    {"Gpp_1km_mean": "0.1277"},
    {"PsnNet_1km_mean": "0.04215"},
    {"zz_delt_vp": "22.58"},
    {"proporcion_pastizal": "2.301"},
    {"PsnNet_1km_wetstd": "0.04026"},
    {"prob_plaga": "0.00052"},
    {"proporcion_agricultura": "0"},
    {"Gpp_1km_wetstd": "0.1151"},
    {"dem30_sd1000": "0"},
    {"PsnNet_1km_drystd": "0.0287"},
    {"DiametroCopa_media": "0.00387"},
    {"dem30_mean1000": "0"},
    {"DiametroNormal_desvest": "0.0219"},
    {"AlturaFusteLimpio_desvab": "0.03768"},
    {"proporcion_matorrales": "0.1948"},
    {"proporcion_asentamientos": "0"},
    {"prob_arip_pie": "0.001555"},
    {"AlturaTotal_desvest": "0.0219"},
    {"PsnNet_1km_drymean": "0.06926"},
    {"prob_hojarasca": "0.2915"},
    {"AlturaFusteLimpio_media": "0.058"},
    {"proporcion_bosques": "0"},
    {"DiametroCopa_desvest": "0.007625"}
      ]
 }
}
```

Once again we have a slightly poorer performance: rms increases from 3.4 a 3.5 and the error rate from 49.3% to 49.9%. This model could be further improved by adding interactions, this model oversimplifies the relationship between delta_vp and its parents.