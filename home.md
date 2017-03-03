![BcorePlotting](/uploads/d0248da45d3d83701fa31c4b302f6f53/BcorePlotting.png)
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
#### [assignMappingSpecs](assignMappingSpecs)
Maps colors (To Do: also point sizes) to individual samples based on sample membership in a user-specified attribute (e.g. Treatment)
##### Details
Language: R  
Required Package: NA  
Function: NA  
#### [assignLabelSpecs](assignLabelSpecs)
Assign sample labels to plotting points, or map specific point types to samples based on membership in user-specified attribute.
##### Details
Language: R  
Required Package: NA  
Function: NA  
#### [createLegend](createLegend)
Creates legend object with colors (and shapes, if desired) mapped to appropriate user-specified attribute. Default position is top-right corner of plot, but can be adjusted.
##### Details
Language: R  
Required Package: NA  
Function: NA  
#### [makeMDSplot](makeMDSplot)
Takes a matrix of counts (rows = observations; columns = samples) and plots them on a 2D scatterplot that approximates the fold change between samples. Calls assignMappingSpecs, assignLabelSpecs, and createLegend
##### Details
Language: R  
Required Package: limma  
Function: plotMDS()  
#### [setColSpecs](setColSpecs)
Will override default clustering methods in makeHeatmap to sort columns by specific attribute.
##### Details
Language: R  
Required Package: NA  
Function: NA  
#### [makeHeatmap](makeHeatmap)
#### [getCidFromHeatmap](getCidFromHeatmap)

## MultipleTestingCorrection.R

#### [qcQ_wrapper](qcQ_wrapper)
#### [qcQvalues](qcQvalues)
#### [qc.clusters](qc.clusters)