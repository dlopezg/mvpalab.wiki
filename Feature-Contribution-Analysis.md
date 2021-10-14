## Feature contribution analysis: overview

Usually, classification algorithms are treated as black-boxes. However, highly useful information can be extracted out under specific circumstances. For example, the value of a feature weight, obtained after the training process of SVM models, is sometimes correctly interpreted as a measure of its contribution to the model decision boundary. In other words, it is a measure of its importance. 

As shown in Figure 3, the feature weight vector represents the coefficients of `ω`, which is an orthogonal vector to the separation hyperplane. However, as mentioned above, this is valid under certain scenarios (e.g. linear classifiers, use of the same scale for all features, no data transformations such PCA, etc.). 

Even meeting all these requirements, the interpretation of raw feature weights can lead to wrong conclusions regarding the origin of the neural signals of interest. A widespread misconception about features weights is that channels with large weights should be related to the experimental condition of interest, which is not always justified. In fact, large weight amplitudes can be observed for channels not containing the signal of interest and vice versa. To solve this problem, Haufe et al. [[1](https://doi.org/10.1016/j.neuroimage.2013.10.067)] proposed a procedure to transform these feature weights so they can be interpreted as origin of neural processes in space, which leads to more accurate predictions in neuroscience studies.

This useful procedure is implemented in the MVPAlab Toolbox. During any decoding analysis, MVPAlab extracts and saves the raw weight vectors and its Haufe correction in a time-resolved way. Thus, the contribution (or importance) of each electrode to the classification performance can be evaluated at any given timepoint. Additionally, and only if chanel location information is available, MVPAlab can create animated plots representing the evolution of the distribution of weights over a scalp template. This analysis can be computed at group level or only for a specific participant. 

Feature contribution analysis is disabled by default but can be enabled in the configuration file as follows:

```matlab
cfg.classmodel.wvector = true;
```

