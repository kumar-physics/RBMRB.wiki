#RBMRB

RBMRB is an API written in R  to import chemical shift data directly from [BMRB](http://bmrb.wisc.edu/) into R environment 
as a data frame in R. This will facilitate easy access to BMRB data for statistical analysis and data visualization. 

##Installation

### Requirements

RBMRB requires the following packages

* **httr** to import data from BMRB web server
* **reshape2** to format the imported data into a data frame in R. 

If you already have these packages installed, then you may proceed with the installation of RBMRB package, otherwise please install these packages first and then proceed further.

Here is the command to install these packages in R command line 

    install.packages(c("httr","reshape2"))

you may also install packages by navigating through menu in RStudio or R(Mac version)

### Download
Source code can be directly downloaded [here](https://github.com/uwbmrb/RBMRB/blob/master/RBMRB_0.1.tar.gz?raw=true) from GitHub. 

RBMRB can be installed using the following command in R

    install.packages("~/Downloads/RBMRB_0.1.tar.gz",repos=NULL,type="source")

## Usage
BMRB can be used in a similar way like any other library in R. 

    library(RBMRB)


To fetch chemical shift table of a specific entry

    df<-fetchBMRB('15060')



Its also possible to load multiple entries as a single data frame

    df<-fetchBMRB('17074,17076,17077')


These data frames can be reformatted using the function **N15HSQC** to simulate HSQC spectrum from the data frame.

    hsqc<-N15HSQC(df)

Now user can use his own plotting function to visualize HSQC spectrum