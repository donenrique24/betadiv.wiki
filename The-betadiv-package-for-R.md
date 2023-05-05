

# Introduction

The betadiv package implements the adapted dissimilarity indices developed by [Fortin et al. (2020)](https://onlinelibrary.wiley.com/doi/full/10.1111/geb.13080). These indices were adapted from the multiple-site versions of the indices of Simpson, Sorensen and nestedness proposed by [Baselga (2010)](https://doi.org/10.1111/j.1466-8238.2009.00490.x). The adapted indices are population size-independent, so that the dissimilarities of two populations of unequal size can be compared. 

Moreover, because the populations are too large to be entirely measured, the beta diversity is usually assessed using a sample in the vast majority of the cases. The betadiv package implements estimators of the dissimilarity indices that account for the reality of the sampling.   

# References
[Fortin, M., A. Kondratyeva and R. Van Couwenberghe. 2020. Improved Beta-diversity estimators based on multiple-site dissimilarity: Distinguishing the sample from the population. Global Ecology and Biogeography 29: 1073-1084. doi: 10.1111/geb.13080](https://onlinelibrary.wiley.com/doi/full/10.1111/geb.13080)

Fortin, M., A. Kondratyeva and R. Van Couwenberghe. 2020.  [The betadiv package. Version 1.0.2](https://github.com/CWFC-CCFB/betadiv/files/11402451/betadiv_1.0.2.pdf)

# Requirements

To properly work, the betadiv package requires Java (version 8 or later). Please make sure that Java is installed on your computer. For more information, please visit the [J4R requirement page](https://github.com/CWFC-CCFB/J4R/wiki#requirements).

# How to install the betadiv package

To install the betadiv package, just copy and paste these two lines of code in your R console:

~~~R 
install.packages("https://sourceforge.net/projects/repiceasource/files/latest", repos = NULL,  type="source")
install.packages("https://sourceforge.net/projects/divindices.mrnfforesttools.p/files/latest", repos = NULL,  type="source")
~~~

The first line will install the J4R package. The betadiv package actually relies on this package. 

# Estimating beta diversity

To estimate the beta diversity of a population, a sample of sites (or plots) is first required. For the sake of the example, let us consider two populations: parking lots and forests in the Grand Nancy urban area, France. These were sampled in 2015. The species observations in these sample plots are available in a dataset that is provided in the package:

~~~R
library(betadiv)
dataReleves <- betadiv::subsetUrbanEnvironmentNancy
View(dataReleves)
~~~

![View_dataReleves](https://user-images.githubusercontent.com/50317186/236355143-077fa63a-486f-4043-95f0-c70b001c2c26.png)

The fields "stratum", "CODE_POINT" and "Espece" actually refers to the population (either forest or parking), the id of the sample plot and the species that were observed in the plots, respectively. 

The estimation of the dissimilarity indices is called through the getDissimilarityEstimates function. This function requires four parameters:

* dataset: A data.frame object that contains at least two fields: one for the sample plot ids and the other for the species. Each row is actually an observation of a species in a particular plot.
* plotIdField: The name of the field that contains the sample plot id in the dataset.
* speciesIdField: The name of the field that contains the species in the dataset.
* populationSize: The number of units in the population. That is the total number of sample plots that could possibly fit in the population. Under the assumption that the plot size is constant, the population size is calculated as the area of the population divided by the area of a single sample plot.

In this example, we know that the parking lots covered an area of 501 ha in the Grand Nancy and each individual plot has an area of PI x 5^2 = 78.53982 m2. Dividing the total area by the plot area yields a population size of 63 789.3 plots. The function can be called as follows

~~~R
dataParking <- dataReleves[which(dataReleves$Stratum == "parking"),]
indices <- getDissimilarityEstimates(dataParking, "CODE_POINT", "Espece", 63789.3)
~~~

Object indices belongs to the data.frame class and it contains the estimated indices of Simpson, Sorensen and nestedness. In addition to this, it also provides the variance and the standard error of the estimates. Finally, an estimate of the average number of species per plot (alpha diversity) and the total number of species in the population (gamma diversity) is also made available through this data.frame object.

~~~R
View(indices)
~~~

![ViewIndices](https://user-images.githubusercontent.com/50317186/236355140-c0dee24a-7778-43b2-8532-bf5ca6eb252d.png)

# Version history

Date | Version released | Features and bugs fixed | Comments
---------- | ---------- | ---------- | ------ 
2023-05-04      | [1.1.0](https://sourceforge.net/projects/divindices.mrnfforesttools.p/files/betadiv_1.1.0.tar.gz) | | Upgrading to J4R 1.2.1
2020-08-27      | [1.0.2](https://sourceforge.net/projects/divindices.mrnfforesttools.p/files/betadiv_1.0.2.tar.gz)       |  | Improving the documentation and upgrading to J4R 1.0.9 
2020-05-25      | [1.0.0](https://sourceforge.net/projects/divindices.mrnfforesttools.p/files/betadiv_1.0.0.tar.gz)       |  | First stable version 
