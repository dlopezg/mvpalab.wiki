# Prepare your data: Dataset structure and format

MVPAlab is designed to read and work with **epoched data** from two of the most employed preprocessing toolboxes: `EEGLAB` and `FieldTrip`. For a correct operation of MVPAlab Toolbox, epoched data should be previously saved on **one independent file for each subject** using `.mat` format. EEGlab format
`.set` is also supported. The data structure and format should remain unaltered. 

### Epoched EEGLAB data:
If **EEGlab** was used for the data preprocessing, users should save the entire EEG structure for each participant, not only the EEG.data matrix. MVPAlab collects additional information from the data file, such as sampling frequency `EEG.srate`, the location of the electrodes `EEG.chanlocs` or data time points `EEG.times`. 

### Epoched Fieldtrip data:
In the same way, if **FieldTrip** is used, users must save the entire data structure, as MVPAlab reads the required subject’s data from `data.trial`, `data.time` and `data.fsample`.

<br/><br/>

# Graphic User Interface

Once MVPAlab is installed, the graphic user interface can be launched by typing the following command in the MATLAB command line:

`>> mvpalab`

The initial MVPAlab window should appear as shown in the following figure:

![MVPAlab](https://imgur.com/m8RWwir.png)

Using this interface, users can **create new studies**, **open previously created** projects or **open the plotting utility**. 

## Create new study:

Creating new studies in MVPAlab using the GUI is very intuitive. Users only need to specify **(1)** the type of analysis required from the dropdown menu and **(2)** select the study location folder. Results, configuration and other study-related files will be hierarchically stored in this directory. Once everything is selected, clicking the configuration button **(3)** will create the project folder structure and launch the analysis configuration window **(4)**.

![GUI](https://imgur.com/2QwtsDB.png)

## Configure the analysis:

### General configuration:

> A detailed description of the following parameters and techniques can be found in [Analysis configuration](https://github.com/dlopezg/mvpalab/wiki/Analysis-Configuration) section.

Before computing a decoding analysis, additional details of configuration are required. Users have to specify the locations of the epoched datasets **(5)** and label each condition with a condition identifier **(6)**. All the relevant parameters of the decoding analysis are set to its default value and can be modified within this configuration window. These configuration parameters include a wide range of processes that can be executed during the decoding analysis, such as: **(7)** analysis timing, **(8)** feature extraction, **(9)** trial averaging, **(10)** balance datasets, **(11)** dimensionality reduction, **(12)** data smoothing, **(13)** data normalization or enable the computation of the temporal generalization matrix **(14)**. 

![GUI-conf-general](https://imgur.com/RQJaeCD.png)

### Classification model configuration: 

> A detailed description of the following parameters and techniques can be found in [Analysis configuration](https://github.com/dlopezg/mvpalab/wiki/Analysis-Configuration) section.

Additionally, the employed classification models can also be designed here. Users can choose between **(15)** different classification algorithms, **(16)** kernel functions, **(17)** cross-validation strategies, **(18)** model optimization, and **(19)** select several output performance metrics. You can also activate parallel computation **(20)**.

![GUI-conf-model](https://imgur.com/lYGr10k.png)

### Statistical analysis configuration:

> A detailed description of the cluster-based permutation approach can be found in the [Statistics](https://github.com/dlopezg/mvpalab/wiki/Statistics) section.

Finally, users can **(21)** enable and configure a non-parametric cluster-based permutation analysis, which is necessary to draw statistical inferences at the group level. The total number of permutations (at a group **(22)** and subject **(23)** level) as well as the above and below chance significance levels (for **(24)** performance and **(25)** cluster size) can be set in this configuration windows.

![GUI-conf_stats](https://imgur.com/AcTdz7o.png)


## Compute the decoding analysis:
Once the configuration parameters are correctly specified, the computation of the multivariate analysis can be started by clicking the Start analysis button **(26)**. Depending on the size of the dataset and the selected configuration, this process may be time-consuming and CPU/memory demanding. Anyhow, during the computation of the entire analysis pipeline, MVPAlab prompts in the MATLAB command window detailed information of the processes being executed **(27)**.

![GUI-start-analysis](https://imgur.com/lUUyBoQ.png)

## Plot the result:
For the graphical representation of the results, MVPAlab also offers an intuitive plot utility that can be opened by clicking on **(28)** Open plot utility button. This tool enables users to open **(29)**, plot **(30)**, combine and compare **(31)** results of different analyses without dealing with cumbersome lines of MATLAB code. The most common configuration parameters such as **(32)** titles, **(33)** font size, **(34)** axes limits, **(35)** axes labels, or **(36)** color palettes, can be easily configured using this tool. Other parameters **(37)** such as line styles, transparencies, data smoothing or highlighting can be configured for time-resolved analysis, temporal generalization matrices, frequency contribution analyses, and others.

![GUI-result](https://imgur.com/1vQ2L2X.png)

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
