This page provides a commented literature list of own work on relational event models (REM) or relational hyperevent models (RHEM), using the eventnet software or (published or unpublished) predecessor software in its empirical analysis. The listed papers are expected to complement the eventnet tutorials in providing more formal details, a better embedding into related work, and a more thorough discussion of objectives and contributions. They may also point to further illustrating use cases of REM and RHEM.

We emphasize that this is not intended to be a general overview of literature on REM - it exclusively lists own work. To get a better overview of the general REM literature, you may have a look at the references of the listed papers, search for indirect citations and for citations to these papers or references, etc. 

The list below is divided into two parts, work on dyadic REM and work on RHEM, in each of which papers are roughly listed chronologically from older to more recent and/or clustered into further thematic sub-divisions.

## Dyadic REM

### Conditional event-type models

Brandes et al., 2009 propose models for networks of typed, weighted, or signed events by decomposing their probability into a REM for events of any type and a conditional event-type model, specifying a conditional distribution for the type of interaction among two actors, given that these two actors interact at all. The paper also proposes to let the influence of past events decay exponentially over time. Models are illustrated by an analysis of positive and negative interaction in international relations, among others testing the predictions of balance theory.

* Ulrik Brandes, Jürgen Lerner, and Tom A. B. Snijders (2009). [Networks Evolving Step by Step: Statistical Analysis of Dyadic Event Data](https://inf.uni-konstanz.de/exalgo/publications/bls-ness-09.pdf). _Proc. 2009 Intl. Conf. Advances in Social Network Analysis and Mining (ASONAM)_, pp.200-205. IEEE Computer Society. [DOI: 10.1109/ASONAM.2009.28](https://doi.org/10.1109/ASONAM.2009.28)

The above work is extended in Lerner et al., 2013 by controlling for the effects of politically relevant node and dyad covariates and providing a better embedding in international relations research.

* Jürgen Lerner, Margit Bussmann, Tom A.B. Snijders, and Ulrik Brandes (2013). [Modeling frequency and type of interaction in event networks](http://cjssp.uni-corvinus.hu/index.php/cjssp/issue/view/13). _Corvinus Journal of Sociology and Social Policy_, 4(1):3-32.

### Wikipedia edit networks (undo and redo probabilities)

A series of papers applies REM to interaction networks among contributing users of Wikipedia articles. Users can add new text, can delete the contributions of others ("undo"), or can revert previous deletions ("redo"). Togeher these "edit events" determine the evolution of the article's text. In this work we are interested in who typically makes contributions of whom undone (a "negative interaction" interpreted as disagreement) and who typically defends whose contributions against deletion (a "positive interaction" interpreted as agreement). Explanations range from simple network patterns (e.g., signed degrees of users), global reputation of users, signed repetition or reciprocation, over to the predictions of balance theory. Lerner and Lomi (2020a) apply case-control sampling to sample from the large space of "non-events", that is, user dyads on which undo events could have happened but did not.

* Jürgen Lerner and Alessandro Lomi (2017a). [Dominance, Deference, and Hierarchy Formation in Wikipedia Edit-Networks](http://link.springer.com/chapter/10.1007/978-3-319-50901-3_8). In: Cherifi H., Gaito S., Quattrociocchi W., Sala A. (eds), _Complex Networks & Their Applications V_. Springer-Verlag. (Access to the [accepted manuscript](https://inf.uni-konstanz.de/exalgo/publications/ll-ddhfwen-17.pdf) for non-commercial and educational purposes.)
* Jürgen Lerner and Alessandro Lomi (2017b). [The Third Man: hierarchy formation in Wikipedia](https://doi.org/10.1007/s41109-017-0043-2). _Applied Network Science_, 2(1):24.
* Jürgen Lerner and Alessandro Lomi (2020a). [The free encyclopedia that anyone can dispute: An analysis of the micro-structural dynamics of positive and negative relations in the production of contentious Wikipedia articles](https://doi.org/10.1016/j.socnet.2018.12.003). _Social Networks_, 60:11-25. (Access to the [accepted manuscript](https://inf.uni-konstanz.de/exalgo/publications/ll-feacd-19.pdf).)


### Wikipedia edit networks (explaining article quality)

Building on the above articles on the Wikipedia edit network, the following two articles explain the quality of a Wikipedia article by the interaction structure of its team of contributing users, quantified through REM effects in the edit network. A notable finding is that teams adhering more to the predictions of balance theory typically produce articles of lower quality, which may be interpreted as pointing to a "price of polarization" in team work. Seen from a higher level, this work seeks to explain the "outcome" of team work by the structure of team interaction networks.

* Jürgen Lerner and Alessandro Lomi (2019a). [The Network Structure of Successful Collaboration in Wikipedia](http://hdl.handle.net/10125/59700). _Proc. 52nd Hawaii International Conference on System Sciences_, pages 2622-2631.
* Jürgen Lerner and Alessandro Lomi (2019b). [Team diversity, polarization, and productivity in online peer-production](https://link.springer.com/article/10.1007/s13278-019-0569-7). _Social Network Analysis and Mining_, 9(29). (Access to the [accepted manuscript](https://inf.uni-konstanz.de/exalgo/publications/ll-tdppopp-19.pdf).)

### Wikipedia: allocation of attention

Complementing the above papers on the Wikipedia edit network, which model user interaction separately by article, there are two papers seeking to explain "who contributes when to which article". These papers propose REM for the two-mode network of users and articles, in which relational events indicate that a user edits an article at a given point in time. Lerner and Lomi (2018) assess interdependencies between contributions to editing articles and contributions to the articles' talk pages. Both papers apply case-control sampling. The main contribution of Lerner and Lomi (2020b) is a series of experiments seeking to determine the limits of how small a sample could be used to get sufficiently reliable parameter estimates from a network of dozens of millions of nodes and hundreds of millions of events. (In most empirical applications, analysts would typically choose larger samples, determined by available data and/or computational ressources, since there is no need to reduce the sample size to such small numbers.) 

* Jürgen Lerner and Alessandro Lomi (2018). [Let's talk about refugees: Network effects drive contributor attention to Wikipedia articles about migration-related topics](https://link.springer.com/chapter/10.1007/978-3-030-05414-4_17). _Proc. Complex Networks and Their Applications VII_, pages 211-222. Springer International Publishing. (Access to the [accepted manuscript](https://inf.uni-konstanz.de/exalgo/publications/ll-ltar-19.pdf).)
* Jürgen Lerner and Alessandro Lomi (2020b). [Reliability of relational event model estimates under sampling: how to fit a relational event model to 360 million dyadic events](https://doi.org/10.1017/nws.2019.57). _Network Science_, 8(1):97-135. 

### Self-organizing attention networks

Being technically related to the two papers above, but much more focused on the theoretical and substantive contribution, Tonellato et al., 2023 theorize that the structure of self-organizing attention networks results from four mechanisms: focusing, reinforcing, mixing, and clustering. This theory is empirically tested by REM fitted to sequences of attention allocation events in an open-source software community.

* Marco Tonellato, Stefano Tasselli, Guido Conaldi, Jürgen Lerner, and Alessandro Lomi (2023). [A Microstructural Approach to Self-Organizing: The Emergence of Attention Networks](https://doi.org/10.1287/orsc.2023.1674). _Organization Science_. 

### Communication networks (dyadic)

Radhitio et al. (2026) fit REM to communication networks of a ransomware group with an emphasis on how communication patterns (REM effects) change over time.

* Giovanni Radhitio Putra Sadewo, David Bright, Chad Whelan, and Jürgen Lerner. [**Managing Conti: Temporal Dynamics of Managerial Communication in a Ransomware Group**](https://doi.org/10.1177/08944393261478555). _Social Science Computer Review_, 2026. DOI: [https://doi.org/10.1177/08944393261478555](https://doi.org/10.1177/08944393261478555)

### Animal collective behavior

The article below applies REM to analyze data from a feeding experiment with wild jackdaws that have been randomly assigned to two groups. Individuals appearing at specially prepared feeders with a member of their own group get access to high quality food (whereas they get low quality food if they turn to the feeders alone and no food at all if they arrive with a member of the other group). REM have been used to analyze how interaction probabilities change as individuals learn which peers provide the best reward. As a novel methodological contribution, the article designed a variety of permutation procedures to generate controls (i.e., dyads that could have interacted, but did not).

* Michael Kings, Josh J. Arbon, Guillam E. McIvor, Martin Whitaker, Andrew N. Radford, Jürgen Lerner, and Alex Thornton (2023). [Wild jackdaws can selectively adjust their social associations while preserving valuable long-term relationships](https://doi.org/10.1038/s41467-023-40808-7). _Nature Communications_.

## RHEM

Relational hyperevents are time-stamped events connecting a varying and potentially unbounded number of nodes (actors, items, papers, ...) at a time. RHEM have first been published in the non-peer-reviewed preprint Lerner et al., 2019. This preprint may still serve as a concise document providing the core definition of (undirected and directed) RHEM. Different topics from Lerner et al., 2019 have been elaborated in subsequent publications: Lerner et al., 2021 for the analysis of meeting events from the Thatcher contact diaries, Lerner and Hancean, 2023 for the analysis of coauthoring networks, and Lerner and Lomi, 2023 for directed RHEM.

* Jürgen Lerner, Mark Tranmer, John Mowbray, and Marian-Gabriel Hancean (2019). [REM beyond dyads: relational hyperevent models for multi-actor interaction networks](https://arxiv.org/abs/1912.07403). _arXiv preprint arXiv:1912.07403_.

### Undirected RHEM for meeting events

The two papers below specify RHEM for undirected hyperevents (that is, events that may have any number of participants but no distinction into "sources" and "targets") representing meetings or social gatherings. Lerner et al., 2021 illustrates RHEM with the meetings events from former British Prime Minister Margaret Thatcher's contact diaries, which was the initial application triggering the development of RHEM. Lerner and Lomi, 2022, analyzes the canonical Davis, Gardner, and Gardner "Deep South" data, suggests RHEM as a dynamic model for Breiger's "duality" in the case of time-stamped events, proposes ways for visually linking model results back to the original data, and demonstrates that RHEM do not only scale up to big data - but may also scale down to small event networks. 

* Jürgen Lerner, Alessandro Lomi, John Mowbray, Neil Rollings, and Mark Tranmer (2021). [Dynamic network analysis of contact diaries](https://doi.org/10.1016/j.socnet.2021.04.001). _Social Networks_, 66:224-236.
* Jürgen Lerner and Alessandro Lomi (2022). [A dynamic model for the mutual constitution of individuals and events](https://doi.org/10.1093/comnet/cnac004). _Journal of Complex Networks_, 10(2):cnac004.

Lerner et al., 2025 discuss RHEM in the context of the vast body of literature on higher-order networks and illustrate the use of RHEM as null models for temporal hypergraphs, where the illustrating data set is the co-appearance network of actors in Victor Hugo's novel _Les Misérables_

* Jürgen Lerner, Marian-Gabriel Hâncean, and Matjaž Perc (2025). [**Modeling temporal hypergraphs**](https://doi.org/10.1093/comnet/cnaf054). Journal of Complex Networks 13(6). DOI: [https://doi.org/10.1093/comnet/cnaf054](https://doi.org/10.1093/comnet/cnaf054) (Accepted manuscript available as: [https://arxiv.org/abs/2506.01408](https://arxiv.org/abs/2506.01408))

### RHEM and RHOM for coauthoring networks

Lerner and Hâncean, 2023 apply RHEM for coauthoring networks and propose relational hyperevent outcome models (RHOM) to explain the outcome (in this case, scientific impact measured by normalized citation counts as proxies) of publication events. Outcome of past publications may have an influence on future scientific collaboration and, vice versa, the structure and outcome of past publications may explain the outcome of future publications of the same or overlapping coauthor teams. In contrast to the work in Jürgen Lerner and Alessandro Lomi (2019a), listed above, where "outcome" were measured at the network level, in RHOM, outcome varies by event.

* Jürgen Lerner and Marian-Gabriel Hâncean (2023). [Micro-level network dynamics of scientific collaboration and impact: relational hyperevent models for the analysis of co-author networks](https://www.doi.org/10.1017/nws.2022.29). _Network Science_, 11(1):5-35.

### Covid-19 contact-nomination networks

The following two papers by Hâncean et al. propose directed RHEM for case-contact networks, applied to data where positively tested persons ("cases") report a list of other persons ("contacts") they have met during the last few days. Such network data can potentially be used to uncover or test hypothetical pathways of infections. RHEM can potentially solve the issue that contact nominations are inherently non-independent and also allow to test for "network effects", such as repeated co-nominations or reciprocated nominations.

* Marian-Gabriel Hâncean, Jürgen Lerner, Matjaž Perc, Maria Cristina Ghita, David-Andrei Bunaciu, Adelina Alexandra Stoica, and Bianca-Elena Mihaila (2021). [The role of age in the spreading of COVID-19 across a social network in Bucharest](https://doi.org/10.1093/comnet/cnab026). _Journal of Complex Networks_, 9(4):cnab026.
* Marian-Gabriel Hâncean, Jürgen Lerner, Matjaž Perc, Iulian Oana, David-Andrei Bunaciu, Adelina Alexandra Stoica, and Maria Cristina Ghita (2022). [Occupations and their impact on the spreading of COVID-19 in urban communities](https://doi.org/10.1038/s41598-022-18392-5). _Scientific Reports_, 12:14115.

### RHEM for multicast communication networks

Lerner and Lomi, 2023 propose directed RHEM for multicast communication events, such as email messages that have one sender and any number of receivers. The paper elaborates the differences between more general "hyperedge covariates" possible in RHEM and "dyadic covariates" proposed in the work of [Perry and Wolfe, 2013](https://doi.org/10.1111/rssb.12013).

* Jürgen Lerner and Alessandro Lomi (2023). [Relational hyperevent models for polyadic interaction networks](https://doi.org/10.1093/jrsssa/qnac012). _Journal of the Royal Statistical Society: Series A_.

Diviák and Lerner, 2025 apply the model from Lerner and Lomi, 2023 to study multicast communication networks related with three corruption cases.

* Tomáš Diviák and Jürgen Lerner (2025). [Understanding the Mechanisms that Drive Relational Events Dynamics and Structure in Corruption Networks](https://doi.org/10.1007/s10940-025-09605-x). _Journal of Quantitative Criminology_.

A much older form of multicast communication networks, namely letter exchanges and mentions of actors in letters, has been analyzed and modeled with RHEM in:

* José Luis Molina, Jürgen Lerner, and Javier Anton Pelayo: [La dimensión global de la red personal de Martí de Burguès (1756-1809) a partir de sus intercambios epistolares](https://doi.org/10.5565/rev/redes.1101). _REDES_, 37(1):16-25, 2025. [https://doi.org/10.5565/rev/redes.1101](https://doi.org/10.5565/rev/redes.1101)

### RHEM for co-offending networks and other applications in criminology

Bright et al., 2023 propose RHEM for co-offending networks, that is sequences of events in which varying number of actors (offenders) jointly commit crimes.

* David Bright, Giovanni Radhitio Putra Sadewo, Jürgen Lerner, Timothy Cubitt, Christopher Dowling, and Anthony Morgan (2023). [Investigating the Dynamics of Outlaw Motorcycle Gang Co-Offending Networks: The Utility of Relational Hyper Event Models](https://doi.org/10.1007/s10940-023-09576-x). _Journal of Quantitative Criminology_.

In Bright et al., 2024, RHEM are applied to explain the offense types (crime categories) of group or solo offenses with the goal to test whether group offenders are more versatile than solo offenders and whether group offenses facilitate social learning in which newcomers "learn" to commit new types of crimes from more experienced group members.

* David Bright, Jürgen Lerner, Giovanni Radhitio Putra Sadewo, and Chad Whelan. [Offence versatility among co-offenders: A dynamic network analysis](https://doi.org/10.1016/j.socnet.2023.10.003). _Social Networks_, 2024. 

While the previous article explains the crime categories of offense events, the following one "looks at the other side of the coin" and seeks to explain the (group of) offenders of crime events with an emphasis on explaining re-offense probabilities, among others estimating transition probabilities from one crime category to another.

* David Bright, Jürgen Lerner, and Giovanni Radhitio Putra Sadewo. [**Examining co-offending and re-offending across crime categories using relational hyperevent models**](https://doi.org/10.1177/26338076241272864). _Journal of Criminology_, 2024. [https://doi.org/10.1177/26338076241272864](https://doi.org/10.1177/26338076241272864)

The following article introduces a variation of RHEM for two-mode, geo-located co-offending networks, where crime events have participants (first mode) and **geographic locations** (second mode). Several new effects are proposed that test and control actors' tendency to repeatedly commit crimes in the same locations, adjacent locations, or nearby locations. The model can also be applied to other data on events associated with geographic locations.

* David Bright, Jürgen Lerner, Giles Oatley, and Chad Whelan. [**Assessing the geospatial dispersion of crime events in co-offending networks**](https://doi.org/10.1080/17440572.2025.2537146). _Global Crime_, 2025. [https://doi.org/10.1080/17440572.2025.2537146](https://doi.org/10.1080/17440572.2025.2537146)

Calderoni et al (2025) propose and apply RHEM for multiplex networks given by relational hyperevents of two different types: meetings and phone calls. This data allows to test if and how meetings precede communication and vice versa. Diviák et al. 2026 extend this multiplex analysis to co-offending events.

* Francesco Calderoni, Jürgen Lerner, and David Bright. [**The dynamics of criminal collaboration: Multiplex ties in mafia networks**](http://doi.org/10.1111/1745-9125.70026). _Criminology_, 2025. DOI: [http://doi.org/10.1111/1745-9125.70026](http://doi.org/10.1111/1745-9125.70026)
* Tomáš Diviák, Caterina Paternoster, Jürgen Lerner, and Francesco Calderoni. [**Exploring the dynamic interplay between communication and co-offending using relational hyperevent data on an Italian mafia network**](https://doi.org/10.1007/s12117-026-09626-3). _Trends in Organized Crime_, 2026. DOI: [https://doi.org/10.1007/s12117-026-09626-3](https://doi.org/10.1007/s12117-026-09626-3)

Bright et al (2026) apply RHEM to analyze how actors' formal rank in criminal groups, among others, explains tendencies to participate in crime events of various types and to co-offend with members of different groups.

* David Bright, Jürgen Lerner, Hamid Azizi, Chad Whelan, and Callum D. Jones. [**Co-Offending Networks of Outlaw Motorcycle Gangs: The Relationship Between Rank and Participation in Co-Offending**](https://doi.org/10.1080/01639625.2026.2683997). _Deviant Behavior_, 2026. DOI: [https://doi.org/10.1080/01639625.2026.2683997](https://doi.org/10.1080/01639625.2026.2683997)

Diviák and Lerner (2026) is a tutorial-style introductory paper for typical use cases of RHEM in criminology. It covers methods for two frequent types of criminal networks: co-offending networks and communication/coordination networks in criminology.

* Tomáš Diviák and Jürgen Lerner: [**Introduction to using relational hyperevent models to study criminal networks**](https://doi.org/10.1080/17440572.2026.2689945). _Global Crime_, 2026. [https://doi.org/10.1080/17440572.2026.2689945](https://doi.org/10.1080/17440572.2026.2689945)

### Coevolution of collaboration and references to prior work

Variants of RHEM for modeling the coevolution of coauthoring networks and citation networks, as discussed in [this tutorial](https://github.com/juergenlerner/eventnet/wiki/Coevolution-of-collaboration-and-references-to-prior-work-(tutorial)), are proposed in: 
* Jürgen Lerner, Marian-Gabriel Hâncean, and Alessandro Lomi: [Relational hyperevent models for the coevolution of coauthoring and citation networks](https://doi.org/10.1093/jrsssa/qnae068). _Journal of the Royal Statistical Society Series A: Statistics in Society_, qnae068, 2024. [https://doi.org/10.1093/jrsssa/qnae068](https://doi.org/10.1093/jrsssa/qnae068)

This model has been applied in the more substantively oriented paper
* Alejandro Espinosa-Rada, Jürgen Lerner, and Cornelius Fritz: [Socio-cognitive Networks between Researchers: Investigating Scientific Dualities with the Group-Oriented Relational Hyperevent Model](https://doi.org/10.1016/j.socnet.2025.04.005). _Social Networks_, 38, 2025. [https://doi.org/10.1016/j.socnet.2025.04.005](https://doi.org/10.1016/j.socnet.2025.04.005) (Accepted manuscript available [here](https://arxiv.org/abs/2407.21067).)

Moreover, the same model family has been applied in a study of cultural production to analyze collaboration and use of shared stylistic references of filmmakers by:
* Katharina Burgdorf, Mark Wittek, and Jürgen Lerner: [Communities of Style: Artistic Transformation and Social Cohesion in Hollywood, 1930 to 1999](https://doi.org/10.1177/23780231241257334). _Socius_, 10, 23780231241257334, 2024. [https://doi.org/10.1177/23780231241257334](https://doi.org/10.1177/23780231241257334)

### RHEM with time-varying and non-linear effects

Boschi et al. 2026 propose RHEM whose effects can be time-varying, non-linear, or jointly time-varying and non-linear (TVNLE). This is a major addition to previous RHEM that typically assume effects to be constant over time and to be a linear function of a given hyperedge covariate. The model is illustrated on simulated data and on empirical data on a large publication network (the same data as used in Lerner, Hâncean, and Lomi 2025, listed above). However, the techniques to estimate time-varying and/or non-linear effects are orthogonal to the definition and computation of covariates, so that this model extension could in principle be applied to any RHEM or REM. Code to fit TVNLE models can be found in workshop material on REM and RHEM by Martina Boschi, Melania Lembo, Ernst Wit, and Jürgen Lerner, see the following two links: [https://github.com/martinaboschi/ExtendingREM](https://github.com/martinaboschi/ExtendingREM) and [https://github.com/martinaboschi/REM2point0](https://github.com/martinaboschi/REM2point0)

* Martina Boschi, Jürgen Lerner, and Ernst C. Wit. [**Beyond linearity and time-homogeneity: Relational hyper event models with time-varying non-linear effects**](https://doi.org/10.1016/j.socnet.2026.02.001). _Social Networks_ 86:120-137, 2026. DOI: [https://doi.org/10.1016/j.socnet.2026.02.001](https://doi.org/10.1016/j.socnet.2026.02.001)