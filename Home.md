#RBMRB

RBMRB is a library to download and access chemical shift data directly from [BMRB](http://bmrb.wisc.edu/) into R environment as a data frame in R. This will facilitate easy access to BMRB data for statistical analysis and data visualization. RBMRB is using the [BMRB API](https://github.com/uwbmrb/BMRB-API) in the back end. 

##Installation

### Requirements

RBMRB requires the following packages

* **data.table** to import data from BMRB web server
* **httr** to format the imported data into a data frame in R. 
* **rjson** to deal with BMRB-API
* **ggplot2** to simulate spectra
* **plotly** for interactive graphics in simulated spectra

It is highly recommended that you install all above packages in R, before installing RBMRB library. 
If you have already installed above listed packages, then you may proceed with the installation of RBMRB package, otherwise please install these packages first and then proceed further.

Here is the command to install these packages in R command line 

    install.packages(c("data.table","httr","rjson","ggplot2","plotly"))

you may also install packages by navigating through menu in RStudio or R(Mac version)

### Download
Source code can be directly downloaded [here](https://github.com/kumar-physics/RBMRB/raw/master/RBMRB_1.0.tar.gz) from GitHub. 

RBMRB can be installed from source using the following command in R

    install.packages("~/Downloads/RBMRB_1.0.tar.gz",repos=NULL,type="source")

## Usage
BMRB can be used in a similar way like any other library in R. 

    library(RBMRB)


To fetch chemical shift table of a specific entry

    df<-fech_entry_chemical_shifts(15060)



Its also possible to load multiple entries as a single data frame

    df<-fech_entry_chemical_shifts(c(17074,17076,17077))


These data frames can be reformatted using the function **convert_cs_to_n15hsqc** to simulate HSQC spectrum from the data frame.

    hsqc<-convert_cs_to_n15hsqc(df)

Now user can use his/her own plotting function to visualize HSQC spectrum

1H-15N HSQC spectrum can be simulated directly from BMRB database 

    spectrum1<-simulate_n15hsqc(c(17074,17076,17077))
More information is available in help [pages](https://github.com/kumar-physics/RBMRB/blob/master/man/RBMRB.html?raw=true)