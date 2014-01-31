The local installation involves two steps.

**Step 1:**

The R package 'devtools' provides an installation routine for source packages from github. Install (if it is not installed on your machine yet) and load the package library with

`install.packages(pkgs = "devtools")`

`library("devtools")`

**Step 2:**

Use devtools to download and install RHYPE from github directly.

`install_github("rcapell/RHYPE@master", password = "")`

`library("devtools")`