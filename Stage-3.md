
After testing the approach of training the networks only on INFyS plots, 10-fold cross validation and visual inspection of resulting maps proved these to be unsatisfactory. An explanatory analysis of the constrast between the INFyS based sample and the entirety of the Mexican territory confirmed the INFyS plots don't account for enough variation on the target variable "zz_delt_vp" and some covariates to produce a solid IE map.  We then turned to training the networks with a random sample of 70% of the whole dataset and used the remaining 30% for testing its performance.  We particularly looked into the correlation of the output of the trained networks with the target variable.
  
We tried to improve the performance of the network by adding a link from "ZVH" directly to "zz_delt_vp" because we have notice by doing some exploratory analyses that the influence of this factor can be substantial.  The rationale may be that there are some ZVH that are more prone to degradation. We also tried the simplest approach to the BN modelling using a naive arrangement of nodes.  Despite the known limitations that this simple arrangement has, it has been found in many applications that it is capable of fairly good performance.  Finally we used two algorithms to train the networks: 1) standard bayesian scoring and 2) expectation maximization (EM) both as implemented in NETICA (r). The results are shown in the following table and the maps below.


|var|cor|
|---|---|
|CV_B_EM| 0.7415841|
|CV_B_Scores| 0.7452691|
|CV_B_with_extra_ZVH| 0.7656262|
|CV_C_Scores| 0.7414700|
|full_naive_EM| 0.5653273|
|full_naive_scores| 0.5672241|

Our results demonstrate that the naive topology of the network was actually fairly capable to recover a big proportion of the pattern in the target variable.  However the expert judgment arrangements that we tried performed much better.  They were developed by expert judgment which was also helped with some ideas suggested by the use of a tree augmented networks (TAN) discovery algorithm.

#### CV_B

![CV_B_Scores](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/CV_B_Scores.png)

#### CV_B with zvh to delt_vp

![CV_B_from stage_2_with_zvh_to_delt_vp_Scores](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/CV_B_from%20stage_2_with_zvh_to_delt_vp_Scores.png)

#### CV_C

![CV_C_Scores](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/CV_C_Scores.png)

#### full_naive
![full_naive_nodes_from_CV_A_stage_2_Scores](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/full_naive_nodes_from_CV_A_stage_2_Scores.png)
