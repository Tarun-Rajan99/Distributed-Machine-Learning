# Distributed Machine Learning

Completed as part of the **Big Data: Statistical Scalability with PySpark coursework for an MSc in Statistics**, this project collection explores scalable statistical modelling with Hadoop MapReduce and Apache Spark, alongside distributed Bayesian inference and clustering.

## Coursework context

The coursework specified statistical models, implementation tasks and theoretical questions. The reports contain derivations, code listings, results and interpretation. The Spotify audio-feature clustering study forms an additional applied analysis within the second coursework.

This repository presents the submitted reports. Original standalone scripts, notebooks, datasets and model artefacts are not available here; implementation code is reproduced within the PDFs. The reports have not been rerun or converted into executable scripts.

## 1. Poisson matrix factorisation and movie genre classification

[Read Coursework 1](reports/coursework_1.pdf)

The first coursework examines scalable latent-factor modelling of user-movie count data, followed by classification using learned movie representations.

- Express variational parameter updates as sums over observations within the statistical query framework.
- Implement iterative Poisson matrix factorisation with Hadoop Streaming mapper and reducer stages.
- Implement the corresponding updates with PySpark RDDs, broadcast parameters, `flatMap` and `reduceByKey`.
- Construct movie feature representations and compare multinomial logistic regression, decision trees and random forests using Spark ML.
- Discuss the Big Data Paradox and the distinction between sample size and representativeness.

The report presents matching selected parameter estimates for the Hadoop and Spark implementations. Its genre-classification results are modest, and the discussion considers the limitation of assigning a single genre to movies that may span multiple genres.

## 2. Scalable statistical inference and applied clustering

[Read Coursework 2](reports/coursework_2.pdf)

The second coursework combines statistical derivations with distributed data analysis:

| Topic | Analysis |
| --- | --- |
| Cycle-hire activity | Process Santander trip data in Spark, estimate station-level Poisson rates and examine event-time diagnostics |
| Distributed Bayesian inference | Derive Wishart subposteriors and compare consensus Monte Carlo combinations with a full-data reference; examine subsampling estimators and distributed updates |
| Sequence models | Derive a mixture of first-order Markov models and associated variational updates |
| Change detection | Examine a multivariate EWMA control chart and the implications of a rank-deficient covariance matrix |
| Spotify track clustering | Build Spark ML preprocessing and k-means pipelines, compare full and reduced audio-feature sets, and assess cluster counts using silhouette scores |

The Spotify analysis explores potential groupings for content-based recommendation. It does not implement or evaluate an end-to-end recommendation system. The report discusses overlapping musical characteristics, feature redundancy and the limited separation of the resulting clusters.

## Tools represented in the reports

Python, Hadoop Streaming, HDFS, PySpark RDDs and DataFrames, Spark ML, NumPy, SciPy and Matplotlib.

## Repository guide

```text
README.md
reports/
    coursework_1.pdf
    coursework_2.pdf
```

Each report retains its original question structure, code listings, figures, references and numerical results. The README provides a project-oriented guide to the work.
