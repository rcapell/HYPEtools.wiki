 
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

### Install Development Version Option 1: From package file

**This option is recommended for standard users.**

For the package installation, simply download the latest release from the HYPEtools repo: [Releases](https://github.com/rcapell/HYPEtools/releases), and download either the binary release (zip file, Windows) or source release (tar.gz file, Linux). Install on your machine with R command:

``` R
install.packages(pkgs = "/path/to/your/downloaded/file", repos = NULL)`
``` 

Alternatively use the local package installation routine of your R GUI.

Use the same command for updating. There should be no problems, but to be safe you can remove previously installed versions before installing the new one by running this command:

``` R
remove.packages("HYPEtools")`
``` 

**Always unload HYPEtools before updating.** Close all running R processes and start a new instance to be safe.

***

### Install Development Version Option 2: From source

Option 2 provides quick access to the latest development stage of the package using the 'devtools' package. Typically, you would use this only if you agreed with me to test some new functionality.

**This option requires Rtools to be installed under Windows** (see the R homepage for details on how to do that). Under Linux, this works with an existing R installation out of the box. Under MacOS, only the second option has been tested and works if a gfortran-4.8 compiler is installed, these two commands have been tested to get and install a working gfortran version on MacOS (from a [stackoverflow answer](http://stackoverflow.com/questions/23916219/os-x-package-installation-depends-on-gfortran-4-8)):

    curl -O http://r.research.att.com/libs/gfortran-4.8.2-darwin13.tar.bz2
    sudo tar fvxz gfortran-4.8.2-darwin13.tar.bz2 -C /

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
