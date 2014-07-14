**There are two options:** either you install the compiled binary (Windows) or bundle (Linux), or you install from source using the 'devtools' package. The second option requires Rtools to be installed under Windows (see the R homepage for details on how to do that). Under Linux, this works with an existing R installation out of the box.

Updating to newer versions probably involves the same steps (to be confirmed). Make sure to unload installed versions of RHYPE first, e.g. using `detach("package:RHYPE", unload = T)`

### From package file

For the package installation, go to the RHYPE repo (e.g. using the blue link on top of this page), and download as zip file (grey button in lower right corner of the page) OR download a github RHYPE release zip file. **Please read note below!** Unzip the downloaded repo and install either the zip (Windows) or tar.gz (Linux) file with the highest version number in the 'package' folder with R command:

`install.packages(pkgs = "path/to/your/file", repos = NULL)`
 (alternatively use the local package installation routine of your R GUI.)

**NOTE: You MUST unzip the downloaded zip file first, even though it may have the same name as the installable RHYPE binary zip which is located in the 'package' folder within the downloaded zip file.**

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
