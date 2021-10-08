## Defining a configuration file

For the sake of clarity and code organization, we recommend to include all the configuration code for a specific decoding analysis in an external configuration `.m` file. This file should be executed before the computation of the multivariate decoding analysis. This recommendation, however, is not mandatory and more experienced users can design their own scripts according to their needs and preferences. 

For both scenarios, all the available configuration parameters in MVPAlab Toolbox will be described in detail during this section.

## Participants and data directories

The first required information that should be specified by the user is the working directory and the location of the dataset to be imported and analyzed. This includes, for each class or condition, the name of each individual subject data file and the complete path of the class folder. These parameters can be defined in the configuration file as follows:

```matlab


% Working directory:
cfg.location = pwd;

% Conditions data paths:
cfg.study.dataPaths{1,1} = 'C:\...\class_a\'; % Condition A
cfg.study.dataPaths{1,2} = 'C:\...\class_b\'; % Condition B

% Subjects data files:
cfg.study.dataFiles{1,1} = { % Condition A
     ‘subject_01.mat’, 
     ‘subject_02.mat’, 
     ‘subject_03.mat’
};

cfg.study.dataFiles{1,2} = { % Condition B
     ‘subject_01.mat’, 
     ‘subject_02.mat’, 
     ‘subject_03.mat’
};


```