Event network analyzer (eventnet) is a software for the statistical analysis of networks of relational events.

To use eventnet, download the file [eventnet-0.5.6.jar](https://github.com/juergenlerner/eventnet/raw/master/jars/eventnet-0.5.6.jar) and start the program by double-clicking or via the command `java -jar eventnet-0.5.6.jar`. Eventnet is written in java and needs the <a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html">java runtime environment (JRE)</a>, Java 8 or higher.

Relational hyperevent models (RHEM) can be analyzed with eventnet.hyper which is an extension of eventnet to events involving any number of actors or nodes. To use eventnet.hyper, download the file [eventnet.hyper-0.5.jar](https://github.com/juergenlerner/eventnet/raw/master/jars/eventnet.hyper-0.5.jar). 

## First steps and tutorials.

A first introduction to eventnet is provided in the [first-steps tutorial](First-steps-(tutorial)).

More details can be found in the [basic tutorial](Basic-tutorial).

The [tutorial on structural balance](Structural-balance-(tutorial)) specifically demonstrates how to test the predictions of balance theory in networks of positive and negative interaction events. Adding to more basic tutorials, it illustrates two main issues: (1) how to assess the effect of exogenously given covariates (that is, externally defined properties of nodes or dyads) on dyadic interaction and (2) the different possibilities to model interaction events that are typed and/or weighted. 

We further illustrate how to [analyze large event networks](https://github.com/juergenlerner/eventnet/wiki/Large-event-networks-(tutorial)), comprising millions of nodes and hundreds of millions of events.

Relational hyperevent models **(RHEM)** can be analyzed with eventnet.hyper which is an extension of eventnet to events involving any number of actors or nodes, such as meetings, co-authoring, multi-cast communication (e.g., email), or citation networks. A first introduction of RHEM with eventnet.hyper is provided in the [RHEM first steps tutorial](https://github.com/juergenlerner/eventnet/wiki/RHEM-first-steps-(tutorial)), which illustrates the analysis of meeting events in the "Southern Women Data" from Davis, Gardner, and Gardner.

RHEM for directed hyperevents are explained in the [tutorial on RHEM for multicast interaction networks](https://github.com/juergenlerner/eventnet/wiki/Directed-RHEM-for-multicast-interaction-(tutorial)). That second RHEM tutorial also explains how to specify effects based on actor-level (node-level) attributes. It uses example data from the Enron email corpus.

A different type of information is provided in the [**Troubleshooting help page**](https://github.com/juergenlerner/eventnet/wiki/Troubleshooting-(help)). You would look into this page if you have read one or few tutorials but you could not reproduce the examples there - or you could not adapt them to your own project. The help page goes through a list of common or less common errors and tries to suggest solutions.

## Training
Moreover, training **workshops or courses** introducing eventnet are offered at the following conferences or summerschools.
* [**REM beyond dyads: relational hyperevent modeling with eventnet (beginners and advanced)**](https://eusn2023.org/), within the _European Conference on Social Networks (EUSN 2023)_, Ljubljana, Slovenia. 4-8 September 2023 (the RHEM workshop is on Sept 4, afternoon and Sept 5, morning).
* [**Relational Event Models (REMs) for the Analysis of Social Networks: A Hands-on Introduction**](https://www.gre.ac.uk/bus/events/nusc), part of the _NUSC Summer School in Network and Data Science_, Greenwich, UK. 19th - 23rd June 2023 (the REM course is on June 21st and 22nd).

**Past training events** 
* **Relational Event Models (REMs) for the Analysis of Social Networks: A Hands-on Introduction**, part of the _NUSC Summer School in Network and Data Science_, Greenwich, UK. 19th - 23rd June 2023 (the REM course is on June 21st and 22nd).
* _International "Winter Course," Theory, Methods and Applications of Personal Networks_, Barcelona, Spain. February 6-10, 2023.
* _REM beyond dyads: relational hyperevent modeling with eventnet_, within the _European Conference on Social Networks (EUSN 2022)_, Greenwich, UK. 12-16 September 2022 (the RHEM workshop is on September 12, afternoon).
* _Relational Event Models (REMs) for the Analysis of Social Networks: A Hands-on Introduction_, part of the _NUSC Summer School in Network and Data Science_, Greenwich, UK. Mon 20th - Sat 25th June 2022 (the REM course is on June 24, 25).
* _International "Winter Course," Theory, Methods and Applications of Personal Networks_, Barcelona, Spain. February 7-11, 2022.
* _European Conference on Social Networks_, Zurich, Switzerland. September 12, 2019.
* _Sunbelt Social Networks Conference_, Montreal, Canada. June 19, 2019.
* _Relational event models for the analysis of social networks_, University of Exeter, Business School. June 3-4, 2019.

## Citation 

For eventnet in general please cite: Lerner and Lomi (2020). [**Reliability of relational event model estimates under sampling: how to fit a relational event model to 360 million dyadic events.**](https://doi.org/10.1017/nws.2019.57) _Network Science_, 8(1):97-135. ([DOI: https://doi.org/10.1017/nws.2019.57](https://doi.org/10.1017/nws.2019.57))

For relational hyperevent models please cite: Lerner, Lomi, Mowbray, Rollings, and Tranmer (2021). [**Dynamic network analysis of contact diaries.**](https://doi.org/10.1016/j.socnet.2021.04.001) _Social Networks_, 66:224-236. ([DOI: 10.1016/j.socnet.2021.04.001](https://doi.org/10.1016/j.socnet.2021.04.001))

## Contact
[J&uuml;rgen Lerner](https://github.com/juergenlerner) [(juergen.lerner@gmail.com)](mailto:juergen.lerner@gmail.com)

## Funding
We acknowledge financial support from [Deutsche Forschungsgemeinschaft (DFG)](http://www.dfg.de/en/) under Project No. **321869138**. From 2017 to 2020: "_Statistical analysis of structural balance in signed social networks_" (LE 2237/2-1) and from 2021 to 2025: "_Statistical analysis of time-stamped multi-actor events in social networks_" (LE 2237/2-2).
