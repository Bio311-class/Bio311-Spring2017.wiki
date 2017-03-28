## Group Resources

* [[Groups 1 and 6]]
* [[Groups 2 and 7]]
* [[Groups 3 and 8]]
* [[Groups 4 and 9]]
* [[Groups 5 and 10]]
* [Group memberships](https://github.com/Bio311-class/Bio311-Spring2017/raw/master/group_membershipBIO311S17-github.txt)

## Goals for today

* **Sign the attendance sheet** (remember that this is part of your class participation grade!)

* Review your focal paper(s) and any supplemental materials to understand how gene expression data was clustered / analyzed 

* Filter, restructure, and reshape your data to put it in a form appropriate for visualization and clustering. A good starting place would be to get your data into a shape that looks something like the `spellman-reformated.csv` data you worked with in earlier class sessions (perhaps with additional columns as appropriate for your data).

  - Here are some steps you *may* have to carry out:
    - Create a derived data frame where you drop rows/columns that are unnecessary for your analyses
    - Filter out any non-coding information from your expression data set
    - transpose your data frame so genes are in columns and treatments (time points) in rows
    - add a column to indicate time of observation (if working with time series)
    - remove any genes with too many missing values (NA)
    - remove any genes that are invariant (i.e. values do not change across the conditions)
  - For creating visualization of time series you may want to cast your data to "long" format 
  - For clustering genes you'll need to be able to create a correlation matrix (or other similarity/dissimilarity matrix) that you can feed to the appropriate clustering algorithm
  - For details on subsetting, filtering, and restructuring review [Working with R Data Frames](https://bio311-class.github.io/Bio311-Spring2017/working-with-data-frames.html)

* Carry out hierarchical and k-medoids clusterings (maybe other clustering methods if you see fit)


