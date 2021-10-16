## Overview

_**Multivariate Pattern Analyses**_, also known as decoding analyses, comprise a set of machine learning models that extract information patterns from multi-dimensional data. One of the most remarkable advantages of these multivariate over univariate techniques is its sensitivity in detecting subtle changes in the patterns of activations, considering information distributed across all sensors simultaneously. 

<br/>

> ![mvpalab-mvpa](https://imgur.com/OR6XizF.png)
> _**Figure. 1. (a) Feature extraction process in simulated data.**_ The feature vectors of each condition and time point consisted of a voltage array for all the scalp electrodes. (b) Cross-validated LSVM classifier. For each time point, an LSVM was trained and tested (stratified k-fold CV, k = 5). Chance level was calculated by permuting the labels.

<br/> 

To obtain the classification performance in a time-resolved way, the _**feature vectors**_ are extracted as shown in Fig. 1. During the feature extraction step, feature vectors are defined as a selection/combination of variables of the original dataset. Typical multivariate analyses use the raw voltage of the signal as a feature for the classification, but other characteristics, such the power envelope of the signal, can also be used as features.

Before computing the multivariate pattern analysis, the MVPAlab Toolbox can execute several preprocessing procedures that may improve the final results in different ways (e.g. increasing accuracy, avoiding skewed results, data normalization, data smoothing, etc.). These procedures and their configuration parameters can be adjusted by the users to meet the required specific analysis conditions.


The classification procedure, for each participant, run as follows:

* For each participant, time-point and trial, two feature vectors (one for each condition or class) are generated, consisting of the raw potential (or any other feature such the power envelope) measured in all electrodes.

* To evaluate the model performance, the classification algorithms are trained and validated, resulting in a single performance value for each time-point and participant. The classification performance at the group level was calculated by averaging these values across participants. The chance level was calculated following the former analysis but using randomly permuted labels for each trial.


## Demo scripts:

To compute a time-resolved Multivariate Pattern Analysis, a classification model is trained and cross-validated for each time point and participant individually, extracting different performance metrics according to the `cfg` structure. All of this process is coded in the function `mvpalab_mvpa(cfg,fv)`, which computes the decoding analysis completely:

<br/>

_**mvpa_demo.m**_
```matlab

%% MVPAlab TOOLBOX - (mvpa_demo.m)
% -------------------------------------------------------------------------
% Brain, Mind and Behavioral Research Center - University of Granada.
% Contact: dlopez@ugr.es 
% -------------------------------------------------------------------------

% Initialize project and run configuration file:
cfg = mvpalab_init();
run cfg_file; % cfg_file_advanced for advanced configuration.

% Load data, generate conditions and feature extraction:
[cfg,data,fv] = mvpalab_import(cfg);

% Compute MVPA analysis:
[result,cfg] = mvpalab_mvpa(cfg,fv);

% Compute permutation maps and run statistical analysis:
% [OPTIONAL]
[permaps,cfg] = mvpalab_permaps(cfg,fv);
stats = mvpalab_permtest(cfg,result,permaps);

% Save cfg file:
mvpalab_savecfg(cfg);

% Plot the results:
run mvpa_plot;

```

This `mvpalab_mvpa()` function returns an updated version of the configuration structure (`cfg`) and the result variable (`result`). Performance values are stored in data matrices `[1 x time x subject]` inside the result variable as shown in the following figure:

<br/>

>![mvpalab-result](https://imgur.com/r14y7yT.png)
> **Figure 2. Data structure of the result file.** Performance values are stored in 1 x timepoint x subject matrices. Group-level performance values can be calculated computing the mean across the third dimension.

<br/>


Here you can find a basic configuration file for the former analysis:

_**cfg_file.m**_

```matlab

%% Basic configuration file for MVPA analysis - Folder and data files:

cfg.analysis = 'MVPA';
cfg.location = pwd;

% Condition indentifiers:
cfg.study.conditionIdentifier{1,1} = 'condition_a';
cfg.study.conditionIdentifier{1,2} = 'condition_b';

% Data paths:
cfg.study.dataPaths{1,1} = 'C:\Users\Cimcyc\Desktop\data\condition_a\';
cfg.study.dataPaths{1,2} = 'C:\Users\Cimcyc\Desktop\data\condition_b\';

% Data files:
cfg.study.dataFiles{1,1} = {'1.mat','2.mat','3.mat'};
cfg.study.dataFiles{1,2} = {'1.mat','2.mat','3.mat'};

```

And finally, the following script generate a graphic representation of the result:




