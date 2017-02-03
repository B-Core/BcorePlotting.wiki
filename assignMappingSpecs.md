[mappingSpecs.pdf](/uploads/27d949adfbdd42e9cd7b68a67faf4723/mappingSpecs.pdf)

### AssignMappingSpecs()
Map colors (To Do: also point sizes) to individual samples based on sample membership in a user-specified attribute (e.g. Treatment).

#### Arguments
| **Argument** | **Type** | **Default** | **Description** |
| :-----------: | :---------:  | :---------: | :-----------|
|attribs|list of vectors|none|List of sample classifications that may be used in clustering. Each list element must have a name describing the classification (e.g. Treatment). Each list element is a vector of strings whose length equals the number of samples (columns) in normmat.|
|oneclass|character vector|none|Must be equivalent to one of the names of attribs. Specifies which attribute will be used for coloring sample labels in MDS plot|
|colorspec|character vector|none|Vector of color specifiers that will be provided for colorRampPalette. Number of colors is not particularly important. Colors are generated per sample based on their membership in `oneclass`|