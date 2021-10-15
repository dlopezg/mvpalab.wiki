## Overview

_**Multivariate Pattern Analyses**_, also known as decoding analyses, comprise a set of machine learning models that extract information patterns from multi-dimensional data. One of the most remarkable advantages of these multivariate over univariate techniques is its sensitivity in detecting subtle changes in the patterns of activations, considering information distributed across all sensors simultaneously. 

To compute a time-resolved Multivariate Pattern Analysis, a classification model is trained and cross-validated for each time point and participant individually, extracting different performance metrics according to the `cfg` structure. All of this process is coded in the function `mvpalab_mvpa(cfg,fv)`, which computes the decoding analysis completely.
