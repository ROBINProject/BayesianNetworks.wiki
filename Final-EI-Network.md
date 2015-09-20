After the exploration conducted in Stage 3, we opted by a final model that included the variables found relevant.  We did a new TAN training using the full data available for Mexico.  Then we did some refinement using configurations regarded as sensible by expert judgement and looking for improvement on the correlation between the expected value produced by the network and the "observed" zz_delt_vp" values.  The CPT were further treated by the NETICA option of smoothing them.  We also tried to include a link between zvh and zz_delt_vp.  The correlations found are shown in the following table.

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

![Final_net_Scores](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/Final_net_Scores.png)

![Final_net_Scores_net](https://github.com/ROBINProject/BayesianNetworks/blob/master/Figures/Final_net_Scores_net.png)


