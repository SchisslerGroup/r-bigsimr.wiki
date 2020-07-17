Welcome to the bigsimr wiki!

## Purpose

## Conventions

### Branches

* **master**
  * Used for stable releases and MINOR releases (see the tags section)
  * Changes to the master branch must be made through a pull request
* **develop**
  * Used for new and potentially unstable features
  * PATCH releases will be incorporated into this branch
  * Any member of the SchisslerGroup or member who is a part of working on bigsimr should have read/write permissions for this branch
* **gh-pages**
  * This is where the online documentation gets uploaded to
  * There is no reason to push to this branch manually

### Tags

* The version number in the description file loosely adheres to [Semantic Versioning](https://semver.org/)
* Until a 1.0 release is agreed upon, there can be backwards compatibility-breaking changes in MINOR and PATCH releases
* Generally we will only release tags for MAJOR and MINOR versions
* PATCH release tags may become more common when there is a 1.0 release

### Style and organization

* This package is built around the conventions described in [R Packages](https://r-pkgs.org/)
* Please use the [tidyverse style guide](https://style.tidyverse.org/) when formatting your code
* The master branch should only contain the code necessary for the user and to pass CRAN checks
  * Extra stuff in the master branch must have a rule in the `.Rbuildignore` file
  * notebooks and scratch code should go in the develop branch or personal branches

### Coding Philosophy

* Functions should do one (small) thing and do it well
* Functions should be composable
* Code should be self-documenting
  * Comments should provide _extra_ information that cannot be inferred from the code
  * If the code does not clearly describe what it does, then the code should be re-written so that it does
* Writing good tests now can save a lot of time later (see the Testing section)

### Testing

* Write tests early and check tests often
* [Kevlin Henney]](https://www.youtube.com/watch?v=azoucC_fwzw) has a lot to say about good unit testing and communication
* Unit tests must be written in the `./tests/testthat` directory and named clearly
* Tests should check a concept
  * E.g. `cor_rand_PD()` must generate a correlation matrix. What are the requirements for a matrix to be a correlation matrix?
    * symmetric
    * positive definite
    * ones in the diagonal
    * all values in the range [-1, 1]
* 

## Issues

Please submit issues [here](https://github.com/SchisslerGroup/bigsimr/issues) with the appropriate tags

## 