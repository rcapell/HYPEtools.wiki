Two options described below:
**Option 1 is recommended for standard users.**
Option 2 provides quick access to the latest development stage of the package using the 'devtools' package. Typically, you would use this only if you agreed with me to test some new functionality.

unless you want to either you install the latest RHYPE release as binary package (Windows) or source package (Linux), or you install the latest development snapshot from source. The second option requires Rtools to be installed under Windows (see the R homepage for details on how to do that). Under Linux, this works with an existing R installation out of the box. Under MacOS, only the second option has been tested and works if a gfortran-4.8 compiler is installed, these two commands have been tested to get and install a working gfortran version on MacOS (from a [stackoverflow answer](http://stackoverflow.com/questions/23916219/os-x-package-installation-depends-on-gfortran-4-8)):

    curl -O http://r.research.att.com/libs/gfortran-4.8.2-darwin13.tar.bz2
    sudo tar fvxz gfortran-4.8.2-darwin13.tar.bz2 -C /

Updating to newer versions involves the same steps. Make sure to first unload installed versions of RHYPE in running instances of R, e.g. using `detach("package:RHYPE", unload = T)`

### Option 1: From package file

For the package installation, simply download the latest release from the RHYPE repo: [Releases](https://github.com/rcapell/RHYPE/releases), and download either the binary release (zip file, Windows) or source release (tar.gz file, Linux). Install on your machine with R command:

`install.packages(pkgs = "path/to/your/downloaded/file", repos = NULL)`

Alternatively use the local package installation routine of your R GUI.

Use the same command for updating. There should be no problems, but to be safe you can remove previously installed versions before installing the new one by running this command:

`remove.packages("RHYPE")`

**Always unload RHYPE before updating.** Close all running R processes and start a new instance to be safe.

### Option 2: From source

The local installation of the source involves two steps.

**Step 1:**

The R package [devtools](https://cran.r-project.org/web/packages/devtools/README.html) provides an installation routine for source packages from github. Install (if it is not installed on your machine yet) and load the package library with R command

`install.packages(pkgs = "devtools")`

`library("devtools")`

**Step 2:**

Use devtools to download and install RHYPE from github directly.

`install_github("rcapell/RHYPE@master")`
Tested under Linux, no account with Github needed.
