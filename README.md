# Samara with R bindings
Samara C++ library with R bindings

## Documentation

The documentation is here :
https://umr-agap.cirad.fr/en/research/scientific-teams/samara-model

## Installation with conda (recommanded for Linux)

### Install conda:
[Conda](https://conda.io) is a package manager that can be installed on Linux, Windows, and Mac.
If you have not yet installed conda on your computer, we recommand to install [miniforge](https://github.com/conda-forge/miniforge), 
you can find instructions and installers in the previous page or in [conda-forge.org](https://conda-forge.org/download/).


### Create a conda enironment with R
```bash
conda create -n samara -c conda-forge rstudio-desktop r-rodbc r-rcpp r-gdata r-stringr
conda activate samara
```

### Clone the repository and Install R samara 
```bash
git clone https://github.com/PhenomenModel/rSamara.git
cd rSamara
rstudio rSamara.RProj
```
From the gui: **Build** then **Install package**

## Installation  for Windows
unfortunately rstudio-desktop is not available for windows in conda.
So for windows direct installation is required.

### R environment
- Install first R from [CRAN](https://cran.r-project.org/bin/windows/base/), click on the first download link
- Install Rtools for building following [CRAN link](https://cran.rstudio.com/bin/windows/Rtools/)
- Install [RStudio](https://posit.co/products/open-source/rstudio)

### Clone the repository and Install R samara 
```bash
git clone https://github.com/PhenomenModel/rSamara.git
cd rSamara
rstudio rSamara.RProj
```

Install Rcpp package, in `console` run `install.packages('Rcpp')` then from the gui: **Build** then **Install package** 

## Layout

In the src directory, the model Samara is implemented in C++:
* processes/processes.h : list all the functions
* util/* : list all the utilities (in/out, time, parameters, ...)

* parameters.h : Parameter management of Artis framework
* rccp_samara.cpp : R bindings (convert to/from R/cpp)
* samara.h / samara.cpp : call t the different models SAMARA with different options (e.g. lodging)
* samara_defines.h : misc functions and defines
* samara_parameters.h : init the samara parameters

## Tutorial
For a detailed tutorial, visit: 

https://github.com/GBeurier/Samara_Tutorial
