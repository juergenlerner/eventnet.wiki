Event network analyzer (eventnet) is a software for the statistical analysis of networks of relational events.

## Overview
	
A single relational event encodes _**who does when what to whom**_. Examples include a person sending an email to another person, a Wikipedia user editing a Wikipedia article, a customer buying a certain product, or a country signing an agreement with another country.

A relational event model, consequently, seeks to explain _who is going to do when what to whom_. Often, events that happen among two nodes might depend on other events that happened before on other pairs of nodes. For instance, Alice might send an email to Bob because, previously, Bob contacted Charlie who then called Alice. Such _network effects_ are typical in the examples mentioned above. The computation of explanatory variables for these network effects - along with the maintenance of the pairs of nodes on which events might happen (the _risk set_) - is one of the main challenges when specifying relational event models.

The **event network analyzer** software tackles this by taking one or several input files, containing lists of relational events, and computing expanatory variables (_statistics_) for all observations, events and non-events, that can then be analyzed by standard statistical software for time-to-event data, such as provided by the package **survival** in the [R software for statistical computing](https://cran.r-project.org/). 
      
## Starting eventnet

To use eventnet, download the [JAR file of the latest version](https://github.com/juergenlerner/eventnet/wiki) and start the program by double-clicking or via the command `java -jar eventnet-x.y.jar`. (The latter option is even preferable since you will get more detailed error messages, if any, and you can increase the memory size. For instance, the command `java -jar -Xmx4g eventnet-x.y.jar` starts eventnet with 4GB memory, etc.)

A graphical user interface (GUI) opens in which you can specify the input data and what eventnet should do with it. All of these specifications can be saved in a **configuration file**, which can be opened in eventnet on the same or a different computer. A saved configuration, thus, ensures reproducibility and can save a lot of work.

##Eventnet configurations

A configuration, together with the input data determines the result. This ensures reproducibility. It is also possible to create or modify the configuration file (which is in XML format) "by hand"; or otherwise and let eventnet execute the computations. Configurations can be saved, loaded, renamed, or executed via the `file` menu and/or in the area on the left-hand side of the eventnet GUI. The content of a configuration is specified in the six tabs in the larger right-hand side of the eventnet GUI. The content of these tabs should be filled in order, from (i) to (vi), since options for latter settings might depend on previous ones.

The six parts of a configuration, specified each in one of the six tabs, are described in the following. (The description below is very short. More details can be found in the [basic tutorial](https://github.com/juergenlerner/eventnet/wiki/Basic-tutorial).)
