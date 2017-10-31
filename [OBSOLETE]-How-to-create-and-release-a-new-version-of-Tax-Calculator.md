
** MUCH OF THIS WIKI ENTRY IS OBSOLETE AND NEEDS TO BE DELETED OR EDITED **

A common practice for a software project is to have *releases*, which are a nice way to identify a "snapshot" of the software project at a moment in time. A software *release* can then be distributed to interested parties. In the case of numerical/mathematical software, it's important for reproducibility to have releases so that others can know exactly what version of a piece of software was used for a given calculation. The `taxcalc` package supports this idiom and regularly releases `taxcalc` with an increasing version number.

In Python, there are a couple of ways to release a unit of Python software (called a *package*). One common way is to release the software on pypi.python.org, which is called the Python Package Index. This is an online resource that is checked when one attempts to install a Python package via `pip`. 

More recently, other solutions have been created to handle the fact that many Python packages have a binary dependency. In this case, many times the Python software is distributed as a *conda package*. With conda packages, instead of just distributing source code, as is done with most packages on pyPI, one creates and then distributes packages with compiled code.

The purpose of this wiki page is to document how one can version and release the `taxcalc` package. This page will provide information for the developer who may be called upon to do this task in the future.

The first task is to version the software and build new conda packages. That is accomplished via the `version_and_release.sh` script. Actually this script will, in addition to creating a new version, upload the new distribution to pyPI.

The next task is to upload the built conda packages to Anaconda Cloud. This is accomplished with the `upload.sh` script.

With these two scripts, you can create a new version of `taxcalc` and release it for easy public use.

OG-USA, Tax-Calculator, and B-Tax are each built by [policybrain-builder](https://github.com/open-source-economics/policybrain-builder), which is a single bash script to run `conda build` for each of the packages and, optionally, upload packages to [anaconda.org](http://anaconda.org)