Event network analyzer (eventnet) is a software for the statistical analysis of networks of relational events.

## Overview
	
A single relational event encodes _**who does when what to whom**_. Examples include a person sending an email to another person, a Wikipedia user editing a Wikipedia article, a customer buying a certain product, or a country signing an agreement with another country.

A relational event model, consequently, seeks to explain _who is going to do when what to whom_. Often, events that happen among two nodes might depend on other events that happened before on other pairs of nodes. For instance, Alice might send an email to Bob because, previously, Bob contacted Charlie who then called Alice. Such _network effects_ are typical in the examples mentioned above. The computation of explanatory variables for these network effects - along with the maintenance of the pairs of nodes on which events might happen (the _risk set_) - is one of the main challenges when specifying relational event models.

The **event network analyzer** software tackles this by taking one or several input files, containing lists of relational events, and computing expanatory variables (_statistics_) for all observations, events and non-events, that can then be analyzed by standard statistical software for time-to-event data, such as provided by the package **survival** in the [R software for statistical computing](https://cran.r-project.org/). 
      
## Starting eventnet

To use eventnet, download the file [eventnet-0.4.jar](https://github.com/juergenlerner/eventnet/blob/master/eventnet-0.4.jar) and start the program by double-clicking or via the command `java -jar eventnet-0.4.jar`.
