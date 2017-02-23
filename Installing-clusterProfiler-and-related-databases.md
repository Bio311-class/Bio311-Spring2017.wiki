Dear Bio 311 participants,

For our class on Thurs, Feb 23 we will be using some new R packages that are associated with a set of R packages called "Bioconductor" (see: https://bioconductor.org). These new packages are rather large, and thus will take some time to install. Furthermore, there is a non-standard mechanism for installing Bioconductor related packages.  

Please use the  commands below in the R console to install these packages **BEFORE** coming to class.

NOTE: during installation you may get a prompt about updating some of the other libraries that are currently installed in your R instance, or installing "from source".  You should answer "No" (or "none") to these question about updating and installing from source.

```r
#---- evaluate in R console ----#

source("https://bioconductor.org/biocLite.R")
biocLite("clusterProfiler")
biocLite("org.Sc.sgd.db")
```
