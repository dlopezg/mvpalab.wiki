## Frequency contribution analysis: overview
The contribution of different frequency bands to the overall decoding performance can be assessed in MVPAlab through an exploratory sliding filter approach. To this end, the original EEG signal can be pre-filtered using a band stop sliding FIR filter. Therefore, different frequency bands can be filtered-out of the original EEG data, producing new filtered versions of the original dataset. 

The classic time-resolved multivariate analysis is now computed for each filtered-out version of the data. The importance of each filtered-out band is quantified computing the difference maps in decoding performance between the filtered and the original decoding results. 

Accordingly, if the classification performance at any given point is higher for the original signal compared to the filtered-out version, then the removed frequency band contains relevant information used by the classification algorithms to discriminate between conditions. This procedure is illustrated in the following figure:

<br/><br/>

![mvpalab-sf](https://imgur.com/eUPihVA.png)
> **Figure 1. Sliding filter analysis diagram.** This analysis compares in a time-resolved way the classification performance between the original dataset and a filtered-out version in which a certain frequency band has been removed. This procedure is repeated for each frequency band (step) returning a classification performance difference map which indicates how each frequency band contributes to the classification performance.

<br/><br/>

By definition, this analysis can be computed in a time-resolved manner (without temporal generalization) and using only the mean accuracy or the AUC as performance metric.

## Configuration:
Several parameters should be defined in the MVPAlab con-figuration structure to compute the sliding filter procedure:

```matlab

cfg.sf.flag   = true;
cfg.sf.metric = ‘auc’;
cfg.sf.lfreq  = 0;
cfg.sf.hfreq  = 40;

cfg.sf.fspac  = 'log';
cfg.sf.nfreq  = 40;

```

* Sliding filter analysis can be enabled or disabled setting the configuration variable (`.flag`) to `true` or `false`. 
* The (`.lfreq`) and (`.hfreq`) variables define the frequency limits in which the analysis will be computed. 
* As mentioned before, mean accuracy (`.metric = 'acc'`) or AUC (`.metric = ‘auc’`) can be selected as performance metrics for this analysis. 
* The number of individual frequency bands that will be removed from the original dataset (frequency resolution) is defined by (`.nfreq`). 

Each of these frequency bands can be linear (`.fspac = 'lin'`) or logarithmically (`.fspac = 'log'`) spaced as shown in the following figure:

<br/><br/>

![mvpalab-filters](https://imgur.com/SmZv0SB.png)
> **Figure 10. Removed frequencies:** magnitude response for both linear and logarithmically spaced band-stop sliding filters. 60 frequency bands, 1408 filter order, Blackman window, 2Hz overlapped bandwidth. 

<br/><br/>

On the one hand, if the frequency bands are linearly spaced, the frequency resolution is equally distributed across the entire spectrum. On the other hand, a higher frequency resolution is found in the low part of the spectrum if the frequency bands are logarithmically spaced. This is especially interesting for investigations focusing in the study of the lower part of the M/EEG spectrum (α,β and θ frequency bands).

The filter design parameters such as filter type (`.ftype`), filter bandwidth (`.bandwidth`), window type (`.wtype`), filter order (`.order`), and others, can also be tuned in the configuration file as follows:

```matlab

cfg.sf.ftype = 'bandstop';
cfg.sf.wtype = 'blackman';
cfg.sf.bw    = 2;
cfg.sf.hbw   = cfg.sf.bw/2;
cfg.sf.order = 1408;

```

**Caution:** Digital filters usually affect brain signals and are commonly applied at many stages from the data acquisition to the final publication. Many undesired events including temporal blurring or signal delays may occur, which may lead to incorrect interpretation of the results. Therefore, an appropriate filter design becomes crucial to prevent (or mitigate) these signal distortions. 

> Please see [[1](https://doi.org/10.1016/j.neuron.2019.02.039),[2](https://doi.org/10.3389/fpsyg.2011.00365)] for a deeper understanding of how brain signals can be affected by filtering processes.


## Frequency contribution analysis: Computation pipeline
The complete sliding filter analysis pipeline is coded in both `mvpalab_import(cfg)` and `mvpalab_sfilter(cfg)` functions: 

```matlab

% Import and filter the dataset:
cfg = mvpalab_import(cfg);

% Compute sliding filter analysis:
[cfg,diffMap,stats] = mvpalab_sfilter(cfg);

```


Due to the elevated RAM requirements of this analysis, the import function stores each filtered versions of the original dataset in a specific folder of your hard drive for each participant individually. The user should consider using an external hard drive for this high-demand analysis.

Then, as explained before, the function `mvpalab_sfilter()` computes and compares the decoding performance of different metrics between the original dataset and each filtered version, returning a difference map structure `diffMap`. The result matrices `[freqs x timepoints x subjects]` for specific performance metrics can be extracted using dot notation (e.g. `diffMap.auc`). Only the mean accuracy and the area under the curve are implemented for this analysis. 

Additionally, if enabled, this function also implements the statistical permutation analysis, returning the `stats` variable, which includes the statistically significant clusters.
