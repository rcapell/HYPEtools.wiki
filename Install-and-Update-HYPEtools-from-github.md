# Install HYPEtools development snapshot

**Updating to newer versions** involves the same steps as installing. Make sure to first unload installed versions of HYPEtools in running instances of R; the easiest way to do this is to close and restart R.


***

## Install from CRAN
The easiest way to install HYPEtools is via CRAN using:
``` R
install.packages("HYPEtools)
```  

***
## Install Development Version
The latest development version of HYPEtools can also be installed from GitHub by following the instructions below:

### Dependencies

HYPEtools imports functions from a number of packages. Install them from CRAN before installing HYPEtools if you do not already have them:

``` R
install.packages(pkgs = c("clipr", "data.table", "dplyr", "htmlwidgets", "hydroGOF", "knitr", "leaflet", 
                          "leaflet.extras", "mapview", "ncdf4", "pbapply", "rlang", "rmarkdown", "sf", 
                          "stringr", "tidyr", "tidyselect"))
```  

***

### Install development version from source

Installing the latest development snaphot provides quick access to the latest HYPEtools developments. Typically, you would use this only if you agreed with me to test some new functionality.

**This option requires Rtools to be installed under Windows** (see the R homepage for details on how to do that). Under Linux, this works with an existing R installation out of the box. We haven't tested MacOS locally recently, but in CRAN tests, it worked. 

The local installation of the source involves two steps.

**Step 1:**

The R package [devtools](https://cran.r-project.org/web/packages/devtools/README.html) provides an installation routine for source packages from github. Install (if it is not installed on your machine yet) and load the package library with R command

``` R
install.packages(pkgs = "devtools")
library("devtools")
```

**Step 2:**

Use devtools to download and install HYPEtools from github directly.

``` R
install_github("rcapell/HYPEtools@master") # Install Without Vignettes`
install_github("rcapell/HYPEtools@master", build_vignettes = T) # Install With Vignettes
```

Tested under Linux, no account with Github needed.
