**There are two options:** either you install the latest RHYPE release as binary package (Windows) or source package (Linux), or you install the latest development snapshot from source using the 'devtools' package. The second option requires Rtools to be installed under Windows (see the R homepage for details on how to do that). Under Linux, this works with an existing R installation out of the box.

Updating to newer versions probably involves the same steps (to be confirmed). Make sure to unload installed versions of RHYPE first, e.g. using `detach("package:RHYPE", unload = T)`

### From package file

For the package installation, simply download the latest release from the RHYPE repo: [Releases](https://github.com/rcapell/RHYPE/releases), and download either the binary release (zip file, Windows) or source release (tar.gz file, Linux). Install on your machine with R command:

`install.packages(pkgs = "path/to/your/downloaded/file", repos = NULL)`

Alternatively use the local package installation routine of your R GUI.


### From source

The local installation of the source involves two steps.

**Step 1:**

The R package [devtools](https://github.com/hadley/devtools‎) provides an installation routine for source packages from github. Install (if it is not installed on your machine yet) and load the package library with R command

`install.packages(pkgs = "devtools")`

`library("devtools")`

**Step 2:**

Use devtools to download and install RHYPE from github directly.

`install_github("rcapell/RHYPE@master")`
Tested under Linux, no account with Github needed.
