The following bayesian networks are based on previous Bayesian networks fitted with Netica, the difference is that the conditional probability table for the node zz_dellta_vp is modified through a local model. 

## CV_B_from stage_2_with_zvh_to_delt_vp

The conditional probability table for the node delta_vp is made of 1840625 distinct parameters, these were estimated in Netica using a Bayesian method based on the counts on each of the 1840625 cells, some of the cells have very few observations leading to some noisy estimations, and therefore inconsitencies in the inference problem. Therefore we tried an alternative estimation procedure that requires fewer parameters, in particular we fitted a regularized logistic multinomial model. 

### Data preparation
There are 3 unobserved levels in the node zvh_31, however, these are considered in the Bayesian Network, thus in order to have an estimation from the model we created *fake* observations by taking a sample of size 10 of observations from a *similar* class, for example, there were no observations in the class *Desierto alvar [Cálido - Muy Lluvioso]*, so we sampled 10 observations from *Desierto alvar [Templado - Muy Lluvioso]* and labeled them as the former.

Fitting the model with 70% of the data was too slow, thus we used a sample from the training set of size 46000 (only 3% of the original training sample), when selecting the sample we made sure we had observations in all levels of delta_vp and zvh_31.

### Model
The model we set up includes some interactions: 

	zz_delta_vp = proporcion_asentamientos + proporcion_agricultura + 
		proporcion_bosques + proporcion_matorrales + proporcion_pastizal + zvh_31 +
    	I(zvh_31 : proporcion_agricultura) + I(zvh_31 : proporcion_bosques) +
    	I(zvh_31 : proporcion_pastizal) + I(zvh_31 : proporcion_matorrales) + e

in the formula above *I(a : b)* represents an interaction between variables *a* and 
*b*, *e* is the error term.

For the model fitting we used the regularized regression method of elasticnet.

### Map

![Map](https://dl.dropboxusercontent.com/u/1351973/conabio/estimaciones_con_zvh.png)


## CV_B_from_stage_2

In this model, the number of parameters involved in the node zz_delt_vp reduces to 59375; nevertheless, we explore the alternative of fitting a local model.

### Model
We tried a very simple model, perhaps there is need of some interactions:

    zz_delta_vp = proporcion_asentamientos + proporcion_agricultura + 
        proporcion_bosques + proporcion_matorrales + proporcion_pastizal + e

### Map

![Map](https://dl.dropboxusercontent.com/u/1351973/conabio/estimaciones_sin_zvh.png)