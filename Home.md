Event network analyzer (eventnet) is a software for the statistical analysis of networks of relational events.

A **relational event** represents time-stamped interaction ( _who does when what to whom_). Examples include a person sending an message to another person, a Wikipedia user editing a Wikipedia article, a customer buying a certain product, or a country signing an agreement with another country. A **relational hyperevent** represents time-stamped interaction among varying and potentially large numbers of "nodes". Examples include meeting events, team work (e.g., coauthoring of papers), multi-cast or "one-to-many" communication such as email, or papers citing lists of other papers in their references. 

Relational (hyper) event models **R(H)EM** seek to model sequences of such interaction events to uncover or test factors explaining that some nodes interact at a higher rate than others. While the core statistical models are well-established in survival or event-history analysis (e.g., Cox regression) and are implemented in numerous free and commercial statistical software packages, typical explanatory variables of REM and RHEM are novel, network-specific, and sometimes conceptually and computationally demanding to understand and implement. This gap is filled by the eventnet software.

To **use eventnet** (for REM and for RHEM), download the file [eventnet-1.3.jar](https://github.com/juergenlerner/eventnet/raw/master/jars/eventnet-1.3.jar) and start the program by either of:
* double-clicking on the JAR file opens the eventnet graphical user interface (GUI)
* typing the command `java -jar eventnet-x.y.jar` opens the eventnet GUI
* typing the command `java -jar eventnet-x.y.jar <configuration_filename.xml>`, where `<configuration_filename.xml>` is the name of a file containing a fully specified eventnet configuration, executes this configuration without opening the GUI.

**To get started, see the tutorials linked below.**

Eventnet is written in java and needs the <a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html">java runtime environment (JRE)</a>, Java 8 (JRE version 1.8) or higher. An alternative to the JRE by Oracle is the [Eclipse Temurin JRE](https://adoptium.net/temurin/releases/).


**Eventnet one** (Version 1.0 or later) comes with three important changes.
* The functionality for dyadic relational event models (REM) and for relational hyperevent models (RHEM) is now provided in a single JAR file (`eventnet-1.0.jar` or later).
* RHEM can now also be specified purely in the graphical user interface (GUI).
* RHEM effects have been completely reorganized. The number of different core types of RHEM statistics could be reduced but a more efficent use of the arguments of statistics actually provides a much larger variation of possible RHEM effects than in prior versions. Note that because of this reorganization, configuration files from versions prior to 1.0 will most likely no longer work with eventnet one. (Note, however, that the JAR files of prior versions are still available at [https://github.com/juergenlerner/eventnet/tree/master/jars/old_versions-0.x](https://github.com/juergenlerner/eventnet/tree/master/jars/old_versions-0.x).)

RHEM effects available in Version 1.0 or later are exhaustively listed and discussed in the [Reference guide on RHEM effects](https://github.com/juergenlerner/eventnet/wiki/RHEM-effects-(reference-guide)). However, users new to eventnet are recommended to first have a look at the more basic tutorials linked below.

## First steps and tutorials.

A first introduction to eventnet is provided in the [first-steps tutorial](First-steps-(tutorial)), which briefly discusses the main parts of the eventnet GUI and then goes step by step through an exemplary analysis with a tiny, made-up dataset.

More details can be found in the [basic tutorial](Basic-tutorial). This tutorial goes step by step through an empirical case-study seeking to explain allocation of attention of contributing Wikipedia users to Wikipedia articles. 

The [tutorial on structural balance](Structural-balance-(tutorial)) specifically demonstrates how to test the predictions of balance theory in networks of positive and negative interaction events. Adding to more basic tutorials, it illustrates two main issues: (1) how to assess the effect of exogenously given covariates (that is, externally defined properties of nodes or dyads) on dyadic interaction and (2) the different possibilities to model interaction events that are typed and/or weighted. 

We further illustrate how to [analyze large event networks](https://github.com/juergenlerner/eventnet/wiki/Large-event-networks-(tutorial)), comprising millions of nodes and hundreds of millions of events.

Relational hyperevent models **(RHEM)** are for events involving any number of actors or nodes, such as meetings, co-authoring, multi-cast communication (e.g., email), or citation networks. A first introduction to specifying RHEM with eventnet is provided in the [RHEM first steps tutorial](https://github.com/juergenlerner/eventnet/wiki/RHEM-first-steps-(tutorial)), which illustrates the analysis of meeting events in the "Southern Women Data" from Davis, Gardner, and Gardner.

RHEM for directed hyperevents are explained in the [tutorial on RHEM for multicast interaction networks](https://github.com/juergenlerner/eventnet/wiki/Directed-RHEM-for-multicast-interaction-(tutorial)). That second RHEM tutorial also explains how to specify effects based on actor-level (node-level) attributes. It uses example data from the Enron email corpus.

Extending the above tutorial, we provide a [tutorial on analyzing the coevolution of collaboration and references to prior work](https://github.com/juergenlerner/eventnet/wiki/Coevolution-of-collaboration-and-references-to-prior-work-(tutorial)), which illustrates how to specify and estimate RHEM for events in mixed two-mode networks. The illustrative empirical example are scientific networks, where events are generated by the publication of scientific papers, written by a team of authors and citing a list of prior papers in their references. Nodes in this network are authors or papers, where authors are connected to the papers they write and papers are connected to the references they cite. Building on the previously described RHEM, this tutorial explains how to specify effects in these interdependent collaboration and citation networks.

RHEM effects available in Version 1.0 or later are exhaustively listed and discussed in the [Reference guide on RHEM effects](https://github.com/juergenlerner/eventnet/wiki/RHEM-effects-(reference-guide)). We recommend that new users should first have a look at least at some of the more basic tutorials linked above and only then read (selected parts of) this more formal reference guide.

A different type of information is provided in the [**Troubleshooting help page**](https://github.com/juergenlerner/eventnet/wiki/Troubleshooting-(help)). You would look into this page if you have read one or few tutorials but you could not reproduce the examples there - or you could not adapt them to your own project. The help page goes through a list of common or less common problems and tries to suggest solutions.

## References

There is a [commented literature list](https://github.com/juergenlerner/eventnet/wiki/References-(list)) of own work on relational event models (REM) or relational hyperevent models (RHEM), using the eventnet software or (published or unpublished) predecessor software in its empirical analysis. The listed papers are expected to complement the eventnet tutorials in providing more formal details, a better embedding into related work, and a more thorough discussion of objectives and contributions. They may also point to further illustrating use cases of REM and RHEM.

## Forum

Use the [**eventnet-users forum**](https://groups.google.com/g/eventnet-users) to discuss all questions, issues, or topics concerning the eventnet software, relational event models (REM), and relational hyperevent models (RHEM).

## Training
Moreover, training **workshops or courses** introducing eventnet are offered at the following conferences or summerschools.

**Next training events**
* Course _Modeling alter nominations with RHEM_ at the [**International "Winter Course," Theory, Methods and Applications of Personal Networks**](https://webs.uab.cat/egolab/ca/16th-personal-networks-course/) February 1-5, 2027. UAB Egolab, Barcelona, Spain.

**Past training events** 
* Course on _relational event models (REM)_ at the **POLNET Method School on Social Network Analysis**, 21-25 September 2026. University of Konstanz, Germany.
* Workshops _Introduction to Relational Event Models_ and _All You Need to Know about Relational Hyper-event Modeling_ (by Martina Boschi and Melania Lembo) at the **Sunbelt Social Networks Conference**, June 22-28, 2026. Daytona Beach, FL.
* Course _Modeling alter nominations with RHEM_ at the **International "Winter Course," Theory, Methods and Applications of Personal Networks**, February 2-6, 2026. UAB Egolab, Barcelona, Spain.
* Workshop _All You Need to Know about Relational Hyper-event Modeling_ (by Martina Boschi and Melania Lembo) and lecture _What and Whom Do We Cite? Relational Hyperevent Models for Citation Networks_ at the **SUPSI Winter School in Network Data Science and Artificial Intelligence**, February 9-13, 2026. USI Lugano, Switzerland
* Courses _Relational event models and their extensions_ and _Data Workshop: REM/RHEM case studies_ at the **5th Summer School in Social Statistics**, September 28 to October 2, 2025 in Gorizia, Italy.
* The workshop **Extending the relational event model** by Ernst Wit, Alessandro Lomi, Jürgen Lerner, Martina Boschi, and Melania Lembo at the _INSNA Sunbelt 2025_, 23-29 June 2025 in Paris, France teaches several basic and advanced concepts on REM and RHEM, including non-linear effects, time-varying effects, polyadic interaction events (hyperevents), and methods to asses the goodness-of-fit.
* RHEM course at the _International "Winter Course," Theory, Methods and Applications of Personal Networks_ February 3-7, 2025. UAB Egolab, Barcelona, Spain.
* REM/RHEM course at the _POLNET Winter School on Social Network Analysis_ 13-17 January 2025. IBEI, Barcelona, Spain.
* _REM beyond dyads: relational hyperevent modeling with eventnet (beginners and advanced)_, within the _INSNA Sunbelt Conference 2024_, Edinburgh. 24-30 June 2024.
* _International "Winter Course," Theory, Methods and Applications of Personal Networks_, UAB Egolab, Barcelona, Spain. February 5-9, 2024.
* _REM beyond dyads: relational hyperevent modeling with eventnet (beginners and advanced)_, within the _European Conference on Social Networks (EUSN 2023)_, Ljubljana, Slovenia. 4-8 September 2023.
* _Relational Event Models (REMs) for the Analysis of Social Networks: A Hands-on Introduction_, part of the _NUSC Summer School in Network and Data Science_, Greenwich, UK. 19th - 23rd June 2023.
* _International "Winter Course," Theory, Methods and Applications of Personal Networks_, Barcelona, Spain. February 6-10, 2023.
* _REM beyond dyads: relational hyperevent modeling with eventnet_, within the _European Conference on Social Networks (EUSN 2022)_, Greenwich, UK. 12-16 September 2022 (the RHEM workshop is on September 12, afternoon).
* _Relational Event Models (REMs) for the Analysis of Social Networks: A Hands-on Introduction_, part of the _NUSC Summer School in Network and Data Science_, Greenwich, UK. Mon 20th - Sat 25th June 2022 (the REM course is on June 24, 25).
* _International "Winter Course," Theory, Methods and Applications of Personal Networks_, Barcelona, Spain. February 7-11, 2022.
* _European Conference on Social Networks_, Zurich, Switzerland. September 12, 2019.
* _Sunbelt Social Networks Conference_, Montreal, Canada. June 19, 2019.
* _Relational event models for the analysis of social networks_, University of Exeter, Business School. June 3-4, 2019.

## Citation 

For eventnet in general please cite: Lerner and Lomi (2020). [**Reliability of relational event model estimates under sampling: how to fit a relational event model to 360 million dyadic events.**](https://doi.org/10.1017/nws.2019.57) _Network Science_, 8(1):97-135. ([DOI: https://doi.org/10.1017/nws.2019.57](https://doi.org/10.1017/nws.2019.57))

For relational hyperevent models please cite:  Lerner and Lomi (2023). [**Relational hyperevent models for polyadic interaction networks**](https://doi.org/10.1093/jrsssa/qnac012). _Journal of the Royal Statistical Society: Series A_.

## Contact

Use the [**eventnet-users forum**](https://groups.google.com/g/eventnet-users) to discuss all questions, issues, or topics concerning the eventnet software, relational event models (REM), and relational hyperevent models (RHEM).

## Funding
We acknowledge financial support from [Deutsche Forschungsgemeinschaft (DFG)](http://www.dfg.de/en/) under Project No. **555455503**. From 2026 to 2028: "_Statistical network analysis of time-ordered social interaction events with internal structure_" (LE 2237/4-1).

Previously the project was also supported by [Deutsche Forschungsgemeinschaft (DFG)](http://www.dfg.de/en/) under Project No. **321869138**. From 2017 to 2020: "_Statistical analysis of structural balance in signed social networks_" (LE 2237/2-1) and from 2021 to 2025: "_Statistical analysis of time-stamped multi-actor events in social networks_" (LE 2237/2-2).

## Third-party material
Below is a list of potentially useful resources related with eventnet, REM, and/or RHEM created by third parties. 

* [**amorem**](https://franciscorichter.github.io/amorem/) - end-to-end simulation, sampling, feature engineering, model selection, and inference for relational event models (REMs) in R - by Francisco Richter, Martina Boschi, Ernst C. Wit, and Melania Lembo offers, among others, variants for timing and closure effects, effects of global covariates, non-linear and/or time-varying effects, and goodness-of-fit tests.
* A tutorial-style comprehensive discussion of many aspects and variants of REM is given in: Martina Boschi and Ernst C. Wit (2026). [**Introduction to Relational Event Modelling**](https://arxiv.org/abs/2604.07063). arXiv preprint [_arXiv:2604.07063_](https://arxiv.org/abs/2604.07063).
* [_Game Changers: A Data-Driven Exploration of Team Design and Network Effects in Board Game Innovation_](https://github.com/creamartin/master_css) by **Martin Koch** illustrates the use of 2-mode RHEM and RHOM for analyzing formation and success of creative teams. 
* Material of the [**REM 2.0 tutorial**](https://github.com/martinaboschi/REM-tutorial) by **Martina Boschi**, **Ruta Juozaitiene**, and **Edoardo Filippi-Mazzola** covers a basic introduction to REM and many advanced topics, such as non-linear, time-varying, or random effects, global covariates, dyadic and triadic covariates and more. It is recommended to start with the [slides](https://github.com/martinaboschi/REM-tutorial/raw/main/01-REM2point0/00-Theoretical-Slides/Rem%202.0.pdf) and then look up the material (code, data) in the other folders.
* Code examples by **Martina Boschi** illustrate how to conduct general [goodness of fit (GOF) tests for REM](https://github.com/martinaboschi/GOF), also applicable to REM and RHEM with non-linear, time-varying, and random effects.