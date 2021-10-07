# Prepare your data: Dataset structure and format

MVPAlab is designed to read and work with **epoched data** from two of the most employed preprocessing toolboxes: `EEGLAB` and `FieldTrip`. For a correct operation of MVPAlab Toolbox, epoched data should be previously saved on **one independent file for each subject** using `.mat` format. EEGlab format
`.set` is also supported. The data structure and format should remain unaltered. 

### Epoched EEGLAB data:
If **EEGlab** was used for the data preprocessing, users should save the entire EEG structure for each participant, not only the EEG.data matrix. MVPAlab collects additional information from the data file, such as sampling frequency `EEG.srate`, the location of the electrodes `EEG.chanlocs` or data time points `EEG.times`. 

### Epoched Fieldtrip data:
In the same way, if **FieldTrip** is used, users must save the entire data structure, as MVPAlab reads the required subject’s data from `data.trial`, `data.time` and `data.fsample`.

<br/><br/>


<br/><br/>

# Building custom scripts:

The intuitive and easy-to-use GUI is not the only way to utilize this software. For those researchers looking for flexibility and automation, MVPAlab implements several high-level functions to easily set up a custom decoding analysis. The complete analysis pipeline can be divided into five main steps and runs as follows:

```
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

Please see Section 2.3 Importing Data and Feature Extraction for a more detailed explanation of the feature extraction process. 
