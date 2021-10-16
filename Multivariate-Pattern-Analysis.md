## Overview

_**Multivariate Pattern Analyses**_, also known as decoding analyses, comprise a set of machine learning models that extract information patterns from multi-dimensional data. One of the most remarkable advantages of these multivariate over univariate techniques is its sensitivity in detecting subtle changes in the patterns of activations, considering information distributed across all sensors simultaneously. 

<br/>

> ![mvpalab-mvpa](https://imgur.com/OR6XizF.png)
> _**Figure. 1. (a) Feature extraction process in simulated data.**_ The feature vectors of each condition and time point consisted of a voltage array for all the scalp electrodes. (b) Cross-validated LSVM classifier. For each time point, an LSVM was trained and tested (stratified k-fold CV, k = 5). Chance level was calculated by permuting the labels.

<br/> 

To obtain the classification performance in a time-resolved way, the _**feature vectors**_ are extracted as shown in Fig. 1. The classification procedure, for each participant, run as follows:

* For each time-point and trial, two feature vectors are generated (one for each condition or class) consisting of the raw potential measured in all electrodes.

* To evaluate the model performance, the classification algorithms are trained and validated, resulting in a single performance value for each time-point and participant. The classification performance at the group level was calculated by averaging these values across participants. The chance level was calculated following the former analysis but using randomly permuted labels for each trial.

To compute a time-resolved Multivariate Pattern Analysis, a classification model is trained and cross-validated for each time point and participant individually, extracting different performance metrics according to the `cfg` structure. All of this process is coded in the function `mvpalab_mvpa(cfg,fv)`, which computes the decoding analysis completely.
