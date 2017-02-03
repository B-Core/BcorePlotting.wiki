![labelSpecs](/uploads/de27e2c04d4fa3147e5f46f40ea722cb/labelSpecs.png)

### assignLabelSpecs()
Assign sample labels to plotting points, or map specific point types to samples based on membership in user-specified attribute.

#### Arguments
| **Argument** | **Type** | **Default** | **Description** |
| :-----------: | :---------:  | :---------: | :-----------|
|extraParams_ls|list of vectors|none|This is a named list of vectors that specify extra plotting parameters, (e.g. list("pch" = c(15,16,17)) to specify 3 different point shapes to use). When combined with makeMDSplot, these arguments are actually passed outside the list as named arguments, and then makeMDSplot compiles them into the `extraParams_ls` list.|
|sampClasses_v|vector|none|This is a vector whose length is the same as ncol(normmat). It contains a non-unique grouping identifier for each sample (e.g. treatment types).|
|uSampClasses_v|vector|none|This is a vector of all of the unique entries in `sampClasses_v`|
|normmat|matrix|none|This is the data matrix of abundances. Rows are observations, columns are samples, cells are counts.|