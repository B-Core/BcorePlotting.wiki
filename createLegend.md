![createLegend](/uploads/55f1462b53b08a7f10c0c1dc1c5998f2/createLegend.png)

### Create Legend
Creates legend object with colors (and shapes, if desired) mapped to appropriate user-specified attribute. Default position is top-right corner of plot, but can be adjusted.

#### Arguments
| **Argument** | **Type** | **Default** | **Description** |
| :-----------: | :---------:  | :---------: | :-----------|
|legendPos_v|vector|"auto"|character vector that specifies where legend should be placed. Default places in upper right-most corner. Can specify using the available legend options, see ?legend|
|uSampClasses_v|vector|none|vector of unique grouping identifiers|
|uPlotColors_v|vector|none|vector of colors created by colorRampPalette. Should be of same length as `uSampClasses_v`|
|pchLegend_v|vector|none|vector of pch values that specify point types for legend. Should be either length 1 or same length as `uSampClasses_v`|