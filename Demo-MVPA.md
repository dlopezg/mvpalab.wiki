## Main script

The following MATLAB code computes a basic decoding analysis. To compute the _temporal generalization matrix_, the `cfg.classmodel.tempgen` parameter should be enabled in the configuration file.


_**mvpa_demo.m**_
```matlab

%% MVPAlab TOOLBOX - (mvpa_demo.m)
% -------------------------------------------------------------------------
% Brain, Mind and Behavioral Research Center - University of Granada.
% Contact: dlopez@ugr.es
% -------------------------------------------------------------------------

% 1. Initialize project and run configuration file:
cfg = mvpalab_init();
run cfg_file; % cfg_file_advanced for advanced configuration.

% 2. Load data, generate conditions and feature extraction:
[cfg,data,fv] = mvpalab_import(cfg);

% 3. Compute MVPA analysis:
[result,cfg] = mvpalab_mvpa(cfg,fv);

% 4. Compute permutation maps and run statistical analysis:
% (OPTIONAL)
[permaps,cfg] = mvpalab_permaps(cfg,fv);
stats = mvpalab_permtest(cfg,result,permaps);

% 5. Save cfg file:
mvpalab_savecfg(cfg);

% 6. Plot the results:
run mvpa_plot;

```

## Plotting scripts

Time-resolved decoding analysis (no statistical significance):

_**mvpa_plot.m**_
```matlab

%% Mean accuracy plot (no statistical significance)
% -------------------------------------------------------------------------
% Brain, Mind and Behavioral Research Center - University of Granada.
% Contact: dlopez@ugr.es
% -------------------------------------------------------------------------

% Initialize and configure plots:
graph = mvpalab_plotinit();

%% Load results if needed: 
load results/time_resolved/acc/result.mat

% Axis limits:
graph.xlim = [-200 1500];
graph.ylim = [.3 .95];

% Axes labels and titles:
graph.xlabel = 'Time (ms)';
graph.ylabel = 'Classifier performance';
graph.title = 'Demo plot (no statistical significance)';

% Smooth results:
graph.smoothdata = 5; % (1 => no smoothing)

% Plot results:
figure;
hold on
mvpalab_plotdecoding(graph,cfg,result);

```

Time-resolved decoding analysis (highlight significant time windows):

_**mvpa_plot.m**_
```matlab

%% Mean accuracy plot (statistical significance)
% -------------------------------------------------------------------------
% Brain, Mind and Behavioral Research Center - University of Granada.
% Contact: dlopez@ugr.es
% -------------------------------------------------------------------------

% Initialize and configure plots:
graph = mvpalab_plotinit();

% Load results and and statistics:
load results/time_resolved/acc/result.mat
load results/time_resolved/acc/stats.mat

% Axis limits:
graph.xlim = [-200 1500];
graph.ylim = [.3 .95];

% Axes labels and titles:
graph.xlabel = 'Time (ms)';
graph.ylabel = 'Classifier performance';
graph.title = 'Demo plot (no statistical significance)';

% Plot significant clusters (above and below chance):
graph.stats.above = true;
graph.stats.below = true;

% Significant indicator:
graph.sigh = .4;

% Title:
graph.title = 'Demo plot (statistical significance)';

% Plot results:
figure;
hold on
mvpalab_plotdecoding(graph,cfg,result,stats);

```



## Configuration scripts

_**cfg_file.m**_
```matlab

%% Basic configuration file for MVPA analysis
% -------------------------------------------------------------------------
% Brain, Mind and Behavioral Research Center - University of Granada.
% Contact: dlopez@ugr.es
% -------------------------------------------------------------------------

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

To compute the temporal generalization matrix, the following line should be added to the configuration file:

```matlab

cfg.classmodel.tempgen = true;

```


Use the following template for advanced configurations of the decoding analysis:

_**cfg_file_advanced.m**_
```matlab

%% Advanced configuration file for MVPA analysis
% -------------------------------------------------------------------------
% Brain, Mind and Behavioral Research Center - University of Granada.
% Contact: dlopez@ugr.es
% -------------------------------------------------------------------------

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

% FEATURE EXTRACTION:
cfg.feature = 'voltage';

% cfg.feature = 'voltage'  - Raw voltage as feature.
% cfg.feature = 'envelope' - Power evelope as feature.

cfg.powenv.method = 'analytic';
cfg.powenv.uplow  = 'upper';
cfg.powenv.length = 5;

% cfg.powenv.method = 'analytic' - Envelope using the analytic signal.
% cfg.powenv.method = 'peak'     - Peak envelopes.

% cfg.powenv.uplow = 'upper' - Select upper envelope.
% cfg.powenv.uplow = 'lower' - Select lower envelope.

% TRIAL AVERAGE:
% cfg.trialaver.order = 'rand' - Random order.
% cfg.trialaver.order = 'seq'  - Secuential order.

cfg.trialaver.flag     = false;
cfg.trialaver.ntrials  = 0;
cfg.trialaver.order    = 'rand';

% BALANCED DATASETS:
cfg.classsize.match = false;
cfg.classsize.matchkfold = false;

% DIMENSION REDUCTION:
% cfg.dimred.method = 'none' - Diemnsion reduction disabled.
% cfg.dimred.method = 'pca'  - Principal Component Analysis.

cfg.dimred.method = 'none';
cfg.dimred.ncomp  = 0;

% DATA NORMALIZATION:
% cfg.normdata = 0 - raw data
% cfg.normdata = 1 - z-score (across features)
% cfg.normdata = 2 - z-score (across time)
% cfg.normdata = 3 - z-score (across trials)
% cfg.normdata = 4 - std_nor (across trials)

cfg.normdata = 0; 

% DATA SMOOTHING:
% cfg.smoothdata.method = 'none'   - Data smooth disabled.
% cfg.smoothdata.method = 'moving' - Moving average method.

cfg.smoothdata.method   = 'none';
cfg.smoothdata.window   = 1;

% ANALYSIS TIMING:
cfg.tm.tpstart   = 0;
cfg.tm.tpend     = 0;
cfg.tm.tpsteps   = 1;

% CLASSIFICATION ALGORITHM:
% cfg.classmodel.method = 'svm' - Support Vector Machine.
% cfg.classmodel.method = 'da'  - Linear Discriminant Analysis.

% cfg.classmodel.kernel = 'linear'     - Support Vector Machine.
% cfg.classmodel.kernel = 'gaussian'   - Support Vector Machine.
% cfg.classmodel.kernel = 'rbf'        - Support Vector Machine.
% cfg.classmodel.kernel = 'polynomial' - Support Vector Machine.

% cfg.classmodel.kernel = 'linear' - Discriminant Analysis.
% cfg.classmodel.kernel = 'quadratic' - Discriminant Analysis.

cfg.classmodel.method = 'svm';
cfg.classmodel.kernel = 'linear';

% HYPERPARAMETERS OPTIMIZATION:
cfg.classmodel.optimize.flag = false;
cfg.classmodel.optimize.params = {'BoxConstraint'};
cfg.classmodel.optimize.opt = struct('Optimizer','gridsearch',...
    'ShowPlots',false,'Verbose',0,'Kfold', 5);

% PERFORMANCE METRICS:
cfg.classmodel.roc       = false;
cfg.classmodel.auc       = false;
cfg.classmodel.confmat   = false;
cfg.classmodel.precision = false;
cfg.classmodel.recall    = false;
cfg.classmodel.f1score   = false;
cfg.classmodel.wvector   = false;

% EXTRA CONFIGURATION:
cfg.classmodel.tempgen = false;
cfg.classmodel.extdiag = false;
cfg.classmodel.parcomp = false;
cfg.classmodel.permlab = false;

% CROSS-VALIDATIONN PROCEDURE:
% cfg.cv.method = 'kfold' - K-Fold cross-validation.
% cfg.cv.method = 'loo'   - Leave-one-out cross-validation.

cfg.cv.method  = 'kfold';
cfg.cv.nfolds  = 5;

% PERMUTATION TEST
cfg.stats.flag   = 0;
cfg.stats.nper   = 100;
cfg.stats.nperg  = 1e5;
cfg.stats.pgroup = 99.9;
cfg.stats.pclust = 99.9;
cfg.stats.shownulldis = 0;

```

