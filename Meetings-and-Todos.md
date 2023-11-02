## 24/01/23

### Compare Endogenous Spatial and Feature-based attention: in particular their temporal dynamics

   * Same participants doing both tasks; same trial sequence. The only thing that changes is the instruction.
   * During cue-to-target period (ISI1): we (1) can decode the attentional meaning of the cue, and (2) “the attentional meaning” was periodically decoded at alpha for SPATIAL and theta and alpha for FEATURE.
   * Proposed interpretation: 
      * SA: alpha = alpha lat + alpha during sustained allocation of attention at a specific location (topo centro-parietal + occipital) 
      * FBA: alpha+theta = theta because we need to explore since we don’t know where the target is going to be (topo neg in post and positif in frontal), Speculation: we need occipital (alpha) and parieto-frontal (theta) to explore.
      * TO DO:
         * Temporal dynamic topo just on theta in FBA, and topo just in alpha for both SA and FBA
         * Then, preselect elec based on decoding topo and then look at the time course of alpha and theta
         * **In the end, these topos & timecourses will just be for illustration because we only wanted to identify frequencies and electrodes in ISI1 using decoding**

   * During the target period (ISI2): 
      * "Decoding is an agnostic way to see when & where attentional focus types are represented”
      * TO DO:
         * Temporal dynamic topo just on theta for FBA and topo just in alpha for both SA and FBA
         * Preselect elec based on decoding topo and then look at the time course of alpha and theta
         * **the goal here will be to test whether theta and alpha 1) do predict behavioral performance and 2) whether they follow different or similar dynamics in valid and invalid trials**




## 16/02/23

* ISI2
   * Need to do contrasts in ISI2 because no good baseline
   * Plot topos of valid vs invalid for theta
   * For theta & alpha:
      * flip topos so that the target is always on the left hemifield

   * Elec selection
      * ... discuss more but based on act patterns in ISI1


## 24/02/23

* ISI2
   * Separate cues to have meaningful flipped topographies (the goal is to be able to say "target is left")

* ISI1
   * Get back to activation patterns
      * check whether the electrodes were flipped for groups, if not flip them (check also what class1/2 is in classif)
      * time courses of the 2-3 clusters (prior: [Cz, FCz], [Parietal (left and right?)], [Occip (left and right?)])


## 13/03/23

* ISI2
    * Check how electrodes were selected in topos of ISI1 classif (to make sure we can motivate the use of these electrodes)
    * from these topos we can see (and later numerically support) that there is a frontal cluster: Cz, C1, C2, FCz, FC1, FC2, Fz
    * we take the occipito-parietal electrodes from the alpha lat: ... to have the same number of elecs per ROI, we exclude CP1 & CP2 because they're the closest to the frontal cluster AND they're probably (to check) the weaker alpha lat effect
    * Once we have the clusters (for FBA & SA, AND alpha & theta):
         * frontal: invalid - valid
         * occi-par: avg targets & distr separately, and plot target_inval-val & distr_inval-val


## 20/03/23

faire diff entre SA-FBA pour chacun des clusters fronto et occip-pariet en theta pour voir si en effet il y a une diff sign entre SA et FBA et si le timing de quand ces diffs apparaisset est intéressant (plus tot pour le distracteur qu'en frontal???)

aussi, cluster test against 0


## 05/05/23

* re-do ISI2 spectral analyses with participant's specific peaks (from ISI1 FOOOF) in ISI2 (theta & Alpha)
    * Looks good! Let's keep these analyses with observers' individual frequencies!
* make a (generalized) linear-mixed model to predict (accuracy) reaction time with main correl amplitude to behav perf, and considering validity and attentional mode (FBA vs SA) as covariates
* check frequency doubling decoding paper (misc_papers/methods/classif)

* remake topos to find the right granularity to see the frontal ones in both attentional modes
* find alpha lat ISI1 script and figure


## 22/05/23

* do LMEs on average per participant (4 lines per pp SA-valid, SA-inval, etc.)
* find a way to plot these results
* SEND THE STUFF TO LAURA/LAURIE (alpha lat last figure & try better steps for classif topos)

## 26/05/23
* play with params for LME (time window etc.)
* make figure alpha lat end interval ISI2
* find alpha lat ISI1 (see above)
* play with act pats topos
* make nice figure theta front distr target
* make behav figure LME (see scrnshot)
* send all of figures in svg


## 25/06/23
* rationale for selecting the clusters: generally we wanted to have equal-size, non-overlapping clusters
    * occipito-parietal: we took the alpha-lat cluster (and removed the only overlapping electrode with the frontal cluster). This cluster comprised 7 electrodes on each side, for illustration the left side cluster was composed of: CP3, P1, P3, P5, P7, PO3, PO7.
    * frontal:
        * We computed the activation patterns (actpats) for the ISI1 classification (see XXX et al 2015).
        * We convolved the actpats time-courses with a gaussian kernel (mu=0 and sigma=3) to lessen actpats noise. The kernel was trimmed at 4*sigma, i.e. for each time point twelve time points preceding, and following it were affected by the convolution, i.e. a 125ms temporal window.
        * We downsampled the actpats to 50Hz to reduce the size of the dataset for the statistical analysis.
        * We ran a spatio-temporal cluster test (i.e. electrodes through time, 1024 permutations) for each attention type separately. These tests yielded activation clusters and corresponding p-values that represented consistent activations across participants.
        * We selected the most significant cluster (associated with the lowest p-value). For FBA, the cluster was significantly different from 0 (p=0.0254). For SA, the cluster was not significant (p=0.1055).
        * We selected electrodes that were present in both FBA and SA clusters.
        * Finally, to equate the number of electrodes between parieto-occipital and frontal clusters we selected electrodes at the center of the "common electrodes" cluster and rejected electrode CP1 and CP2 which appeared in both alpha-lat and activation patterns' clusters.
        * This yielded a cluster of 7 fronto-central electrodes: Cz, C1, C2, FCz, FC1, FC2 and Fz.

* Activation patterns (on Figure 2): We plotted the first 1200ms to keep the inset visible and because it encompasses the largest classification accuracies. We plotted the T-value (against zero) across all participants.


## 20/09/23
* Faire ratio RT/acc et LME sur ça
* Faire figure (e.G. nuage de points) pour représenter relation entre theta amp et ratio perf
* OR plot les coef de regressionn du LME (e.g. fig 1B)

## 06/10/23
* refaire acc-lme avec probit pour tous clusters (hopefully better interactions etc.)


## 09/10/23
* faire correlation RT/acc/theta et faire plot correl avec conf interval (genre courbes) et regression lineaire
* 


## 17/10/23
* faire subplots SA-FBA/front-distr-taarget avec ligne de regr RT-theta invalid (genre rouge) et valid (genre vert)
* faire "ERP" theta FBA-SA separately, to see whether we do have an increase in theta amp from ISI1 in FBA, which could explains why it doesn't move in ISI2 invalid (so 4 curves, FBA-valid, FBA-invalid, etc.)
* check panel 3D on what analysis was this done (probably valid and invalid together right?): YES TOGETHER
* vérifier si freq theta individuelle ou bande theta pour Figures 3 et 4


## 24/10/23 
* faire baseline erp theta correctement
* faire plot behav-theta


## 30/10/23

* something weird is happening with the theta-behav plots
    * these plots represent the theta (by cluster) - RT relationship, separately by attention mode and validity
    * the theta-RT correlations look more or less ok (except for frontal SBA where more theta leads to higher RTs...)
    * but the interactions (between valid and invalid) do not match with LME results
    * IT MIGHT ALL MAKE SENSE:
        * the validity effect in the LME is not interesting (we already saw it in sanity check) and can't be seen here (except in the distributions)
        * the theta*validity interactions would require us to combine SA and FBA data in order to see the (almost) significant effects in distr and target clusters


## 02/11/23

* re-do full trial analysis baselined with 2 curves per cluster from -200-2000: FBA (valid & invalid) & SA (val & inval)
    * the goal is: "more theta in FBA?"
* write mat&meth