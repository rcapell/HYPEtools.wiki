There are two options: either you install the compiled binary (windows) or bundle (linux), or you install from source using the 'devtools' package.


### From package file

For the package installation, go to the 'package' folder in the github repo, download either zip (win) or tar.gz (lin) file and install with

`install.packages(pkgs = "path/to/your/file", repos = NULL)`

or alternatively with the local package installation routine of your R GUI.

### From source

The local installation of the source involves two steps.

**Step 1:**

The R package 'devtools' provides an installation routine for source packages from github. Install (if it is not installed on your machine yet) and load the package library with

`install.packages(pkgs = "devtools")`

`library("devtools")`

**Step 2:**

Use devtools to download and install RHYPE from github directly.

`install_github("rcapell/RHYPE@master", password = "")`

`library("devtools")`