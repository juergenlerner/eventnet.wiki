In this tutorial we illustrate how large networks of relational events, comprising millions of nodes and hundreds of millions of relational events can be analyzed with eventnet. Analyzing such large networks requires the application of two sampling techniques: (1) case-control sampling where non-events (controls) are sampled from the risk set (already described in the [basic tutorial](https://github.com/juergenlerner/eventnet/wiki/basic-tutorial)) and (2) sampling from the observed events, that is, from the sequence of input events. This tutorial assumes that you are familiar with the [first-steps tutorial](https://github.com/juergenlerner/eventnet/wiki/first-steps-(tutorial)) and with the [basic tutorial](https://github.com/juergenlerner/eventnet/wiki/basic-tutorial).

## Study overview
In this study we analyze network effects that drive attention of contributing Wikipedia users to Wikipedia articles. From this aspect, the study is similar to the one described in the [basic tutorial](https://github.com/juergenlerner/eventnet/wiki/Basic-tutorial). However, on this page we describe the analysis of all edit events in the English-language edition of Wikipedia, giving rise to an event network comprising more than 6 million Wikipedia users and more than 5 million Wikipedia articles, connected by more than 360 million relational events. We further describe how the reliability of estimates under sampling can be experimentally assessed by repeated sampling. Results also yield guidelines for choosing the sample size.

## Replication (data, eventnet configuration, and analysis)
[_(top)_](https://github.com/juergenlerner/eventnet/wiki/Large-event-networks-(tutorial))

All edit events are extracted from the [public database dumps](https://dumps.wikimedia.org/) provided by the Wikimedia foundation. We extracted all events in which any registered user uploaded a new revision of any article in the English-language edition of Wikipedia in the time frame from January 15th, 2001 to January 1st, 2018. Users are identified by their user names, articles by their titles, and edit times are given in milliseconds. 

This preprocessed data is available at Zenodo as [**Wikipedia Edit Event Data 2018 (WikiEvent.2018)**](https://doi.org/10.5281/zenodo.1626323) (DOI: `10.5281/zenodo.1626323`). If you are interested in replicating or modifying the analysis described on this page, download the ZIP file `WikiEvent.2018.csv.zip` provided under [this link](https://doi.org/10.5281/zenodo.1626323) and un-zip it on your computer.

The eventnet configuration for replicating the analysis is provided in the file [**`config.test.sampling.reliability.xml`**](https://github.com/juergenlerner/eventnet/raw/master/data/wiki/all_edits/config.test.sampling.reliability.xml). Note that this configuration does not analyze the event network just once. Rather it repeats the analysis 380 times, varying the sample parameters, to experimentally assess the variability of parameter estimates that is caused by sampling. Thus, the configuration contains 380 observations (see the [basic tutorial](https://github.com/juergenlerner/eventnet/wiki/Basic-tutorial#observations)) that are almost identical but vary in the sample parameters as described below.

The computation of explanatory variables can be started with the command `java -Xmx52g -jar eventnet-x.y.jar config.test.sampling.reliability.xml` (where `x.y` is to be replaced by the version number). This will work only if the eventnet JAR file and the event input file `WikiEvent.2018.csv` are in the same directory from which you execute this command. (If not, [update the input directory](https://github.com/juergenlerner/eventnet/wiki/Basic-tutorial#file-tab) or simply move these files to the current directory.) Execution will create a directory `output` in the current directory (you might [change this](https://github.com/juergenlerner/eventnet/wiki/Basic-tutorial#file-tab)) and creates 380 CSV files (one for each observation) containing the computed statistics for all sampled events and controls. Each of these output files can be analyzed, for instance, with the `coxph` function of the R package **survival**, as [described in the basic tutorial](https://github.com/juergenlerner/eventnet/wiki/Basic-tutorial#analyzing-the-output-files-with-r).
      
Updating directories or filenames might also be done by editing the configuration XML file directly, without starting the eventnet GUI, as indicated in the XML code below.

``` xml
  ...
  <input.files accept=".csv" has.header="true" delimiter="SEMICOLON" quote.char="DOUBLEQUOTE">
    <input.directory name="."/>
    <file name="WikiEvent.2018.csv"/>
  </input.files>
  <output.directory name="./output"/>
  ...
```
## Network model
[_(top)_](https://github.com/juergenlerner/eventnet/wiki/Large-event-networks-(tutorial))

Many of the settings provided in the [configuration file](https://github.com/juergenlerner/eventnet/raw/master/data/wiki/all_edits/config.test.sampling.reliability.xml) are similar to those described in the [basic tutorial](https://github.com/juergenlerner/eventnet/wiki/Basic-tutorial). Differences include that in this study we have no event types (all events are edit events) and that we [set a decay with a halflife of 30 days](https://github.com/juergenlerner/eventnet/wiki/Basic-tutorial#attributes-tab) to all attributes. The network effects are given by the [statistics](https://github.com/juergenlerner/eventnet/wiki/Basic-tutorial#statistics-tab) **repetition**, **popularity**, **activity**, **four-cycle**, and the interaction effect of popularity with activity (**assortativity**). The last effect does not have to be computed explicitly by eventnet. 

A crucial difference is in the sampling strategy, defined in all [observations](https://github.com/juergenlerner/eventnet/wiki/Basic-tutorial#observations-tab). In this study, where we analyze 360 million events, we also sample from the observed events, in addition to case-control sampling. This is described in more detail in the next section.

An example script for how to analyze each of the output files with R is given in the following.
``` R
# attach the library
library(survival)
# set the working directory; change potentially
setwd("./output")
# read explanatory variables from any of the output files, for instance 
edit.events <- read.csv2("WikiEvent.2018.csv_EDIT.FIX.00.csv", dec = '.')
# specify and estimate a Cox proportional hazard model
edit.surv <- Surv(time = rep(0,dim(edit.events)[1]), event = edit.events$IS_OBSERVED)
edit.model <- coxph(edit.surv ~ repetition 
                  + article_popularity 
                  * user_activity 
                  + four_cycle
		  + strata(EVENT) 
                  , data = edit.events)
# print model parameters
print(summary(edit.model))
```
