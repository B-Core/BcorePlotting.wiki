# BcorePlotting - The 50,000' View

This repository houses a variety of plotting functions used for QC of bias reduction methods as well as generating visual output for investigators.  The current plotting groups are as follows:

* **SummaryPlots.R** a set of plots that are intended to display various aspects of sample distributions. These plots are useful in determining the efficacy of different bias-reduction methods employed in [BiasReduce.R](http://gitlab.bcore.ohsu.edu/bcore/AbundanceFunctions/blob/master/BiasReduce.R).
* **ClusteringPlots.R** these plots are intended to help determine how samples group with one another. They are often used to investigate expected experimental groupings, but are also useful in determining unexpected sources of bias.
* **MultipleTestingCorrection.R** most, if not all, of our data sets involve very large numbers of observations. These plots help to assess the various false discovery rates that are caused by so many observations.
* **Deprecated.R** this holds older versions of the above plots that may still be used in older code.

# BcorePlotting - The Extreme Close Up

## SummaryPlots.R

#### [summary.plots()](summary.plots)
#### [scatterplot](scatterplot)
#### [plot_raw_v_norm](plot_raw_v_norm)
#### [maplot](maplot)
#### [makePairwisePlotMatrix](makePairwisePlotMatrix)

## ClusteringPlots.R

#### [gene_pcaplot](gene_pcaplot)
#### [plotRatios](plotRatios)
#### [makeMDSplot](makeMDSplot)
#### [makeHeatmap](makeHeatmap)
#### [getCidFromHeatmap](getCidFromHeatmap)

## MultipleTestingCorrection.R

#### [qcQ_wrapper](qcQ_wrapper)
#### [qcQvalues](qcQvalues)
#### [qc.clusters](qc.clusters)