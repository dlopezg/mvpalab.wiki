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

### Create new study:

Creating new studies in MVPAlab using the GUI is very intuitive. Users only need to specify **(1)** the type of analysis required from the dropdown menu and **(2)** select the study location folder. Results, configuration and other study-related files will be hierarchically stored in this directory. Once everything is selected, clicking the configuration button **(3)** will create the project folder structure and launch the analysis configuration window **(4)**.

![GUI](https://imgur.com/2QwtsDB.png)

### Configure the analysis:

**General configuration:** Before computing a decoding analysis, additional details of configuration are required. Users have to specify the locations of the epoched datasets **(5)** and label each condition with a condition identifier **(6)**. All the relevant parameters of the decoding analysis are set to its default value and can be modified within this configuration window. These configuration parameters include a wide range of processes that can be executed during the decoding analysis, such as: **(7)** analysis timing, **(8)** feature extraction, **(9)** trial averaging, **(10)** balance datasets, **(11)** dimensionality reduction, **(12)** data smoothing, **(13)** data normalization or enable the computation of the temporal generalization matrix **(14)**. 

![GUI-conf](https://imgur.com/kFmstIn.png)

**Extra configuration:** Additionally, the employed classification models can also be designed here. Users can choose between different classification algorithms, kernel functions, cross-validation strategies and select several output performance metrics. They can enable the computation of the temporal generalization matrix, activate parallel computation or configure statistical analyses.

