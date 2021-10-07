The intuitive and easy-to-use GUI is not the only way to utilize this software. For those researchers looking for flexibility and automation, MVPAlab implements several high-level functions to easily set up a custom decoding analysis. The complete analysis pipeline can be divided into five main steps and runs as follows:

```matlab
% [1] - Initialize MVPAlab toolbox:
cfg = mvpalab_init();

% [2] - Run the configuration file:
run cfg_file.m

% [3] – Import data and extract feature vectors:
[cfg,data,fv] = mvpalab_import(cfg);

% [4] – Compute a multivariate analysis:
[result,cfg] = mvpalab_mvpa(cfg,fv);

% [5] – Plot the results:
run plot_file.m
```



### Initialize MVPAlab toolbox:
First, the function `mvpalab_init()` initializes the toolbox. This function returns a default configuration structure `cfg`, which consist of all the required configuration parameters for an analysis. Please see the Material and Methods section for a detailed description of each field of the configuration variable.

### Run the configuration file:
For the sake of clarity and for maintaining a clean code organization, all the configuration code should be placed in an external configuration file `cfg_file.m`. This file will be executed after the toolbox initialization. Users should modify this configuration variable to set up the desired configuration for a specific decoding analysis.

### Import data and extract feature vectors:
Once the MVPAlab toolbox is initialized and a specific analysis configured, the function `mvpalab_import(cfg)` imports and preprocess the datasets provided, according to the configuration file `cfg`. This function returns a copy of the preprocessed data `data`, which can be omitted to save memory, and the extracted feature vectors `fv`, which will be the input for the classification models. 

During the feature extraction step, feature vectors are defined as a selection/combination of variables of the original dataset. Typical multivariate analyses use the raw voltage of the signal as a feature for the classification, but other characteristics, such the power envelope of the signal, can also be used as features. These feature vectors are extracted as shown in the following figure:

FOTO

For each participant, timepoint and trial, two feature vectors (one for each condition or class) are generated, consisting of the raw potential (or any other feature such the power enve-lope) measured in all electrodes. The feature vector and data variables are cell arrays structured as follows: `[1 x subjects]`. 
Each cell in `fv` contains a data matrix `X` with the feature vectors of individual subjects `[trials x features x timepoints]` and a logical vector `Y` including the true labels of the subject's dataset. The `data` variable contains, for each condition, a data matrix including the preprocessed dataset `[features x timepoints x trials]`.