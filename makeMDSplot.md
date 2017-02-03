![makeMDSplot](/uploads/9a4785c750024c1a6e72e96581e35cd8/makeMDSplot.png)

### makeMDSPlot()
Takes a matrix of counts (rows = observations; columns = samples) and plots them on a 2D scatterplot that approximates the fold change between samples. Calls assignMappingSpecs, assignLabelSpecs, and createLegend.

#### Arguments
| **Argument** | **Type** | **Default** | **Description** |
| :-----------: | :---------:  | :---------: | :-----------|
|normmat|matrix|none|This is the data matrix of abundances. Rows are observations, columns are samples, cells are counts.|
|attribs|list of vectors|none|List of sample classifications that may be used in clustering. Each list element must have a name describing the classification (e.g. Treatment). Each list element is a vector of strings whose length equals the number of samples (columns) in normmat.|
|oneclass|character vector|none|Must be equivalent to one of the names of attribs. Specifies which attribute will be used for coloring sample labels in MDS plot|
|colorspec|character vector|none|Vector of color specifiers that will be provided for colorRampPalette. Number of colors is not particularly important. Colors are generated per sample based on their membership in `oneclass`|
|plottitle|vector|none|Character string that specifies main title for plots|
|subtitle|vector|NULL|Character string that specifies plot subtitle|
|ngenes|vector|NULL|number of "top" genes for plotMDS to select for in distance calculation|
|legendPos_v|vector|"auto"|character vector that specifies where legend should be placed. Default places in upper right-most corner. Can specify using the available legend options, see ?legend|
|...|vector|none|Any extra plotting parameters to pass to plotMDS. Must be a valid, standard parameter, such as changing plotting points by `pch = `, or changing axis labels via `xlab = `. |