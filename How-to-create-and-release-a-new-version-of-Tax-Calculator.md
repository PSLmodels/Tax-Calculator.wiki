A common practice for a software project is to have *releases*, which are a nice way to identify a "snapshot" of the software project at a moment in time. A software *release* can then be distributed to interested parties. In the case of numerical/mathematical software, it's important for reproducibility to have releases so that others can know exactly what version of a piece of software was used for a given calculation. The `taxcalc` package supports this idiom and regularly releases `taxcalc` with an increasing version number.

In Python, there are a couple of ways to release a unit of Python software (called a *package*). One common way is to release the software on pypi.python.org, which is called the Python Package Index. This is an online resource that is checked when one attempts to install a Python package via `pip`. 

More recently, other solutions have been created to handle the fact that many Python packages have a binary dependency. In this case, many times the Python software is distributed as a *conda package*. With conda packages, instead of just distributing source code, as is done with most packages on pyPI, one creates and then distributes packages with compiled code.

The purpose of this wiki page is to document how one can version and release the `taxcalc` package. This page will provide information for the developer who may be called upon to do this task in the future.

The first task is to version the software and build new conda packages. That is accomplished via the `version_and_release.sh` script. Actually this script will, in addition to creating a new version, upload the new distribution to pyPI.

The next task is to upload the built conda packages to Anaconda Cloud. This is accomplished with the `upload.sh` script.

With these two scripts, you can create a new version of `taxcalc` and release it for easy public use.

These are the steps you should follow:

1. Make sure you set an environment variable "TAXCALC_PACKAGE_DIR" for where you want to keep the temporary packages before uploading

2. Copy the version_and_release.sh and upload.sh scripts to the top of the repo. At the top of the repository, execute `./version_and_release.sh X.X.X` where "X.X.X" is the version number (and git tag) for the new release.

3. Execute `anaconda whoami` to make sure you are the desired user logged in the the Anaconda Cloud account. For official Tax-Calculator releases, you should be the `ospc` user. Contact the Tax-Calculator team for this login info.

4. Next execute `./upload.sh X.X.X` to upload the built packages to the ospc channel.

Done! Now anyone can install the latest `taxcalc` version with `pip install taxcalc` or `conda install taxcalc` and get the new version on their local machine!