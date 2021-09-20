Relational hyperevent models **(RHEM)** can be analyzed with eventnet.hyper which is an extension of eventnet to events involving any number of actors or nodes, such as meetings, co-authoring, multi-cast communication (e.g., email), or citation networks. While relational event models (REM) are for events involving exactly two nodes (for instance, one person making a phone call to another person), RHEM can model events that involve a varying and unrestricted number of nodes. Examples of such relational hyperevents include the following.
* Meetings among any number of participants;
* scientific papers written by any number of authors (co-author networks) or, more generally, teams of any size tackling given tasks or projects;
* persons sending emails to any number of recipients or, more generally, any form of multicast communication
* scientific papers citing any number of other papers; similarly: patents citing other patents
* infected persons transmitting a virus to any number of other persons
* any number of countries signing an agreement.

Note that the examples given above include undirected hyperevents (meetings, co-authoring, team work) and directed hyperevents (multicast communication, citation networks, transmission networks) in which there is a distinction between senders (sources of the event) and receivers (targets of the event). This tutorial illustrates the use of eventnet.hyper to analyze a network of meeting events with undirected RHEM.

## Further information / references

RHEM for meeting events from contact diaries are proposed in
* Lerner, Lomi, Mowbray, Rollings, and Tranmer (2021). [**Dynamic network analysis of contact diaries.**](https://doi.org/10.1016/j.socnet.2021.04.001) _Social Networks_, 66:224-236. ([DOI: 10.1016/j.socnet.2021.04.001](https://doi.org/10.1016/j.socnet.2021.04.001))

A more general view of RHEM, including undirected and directed hyperevents, is given in the non peer-reviewed paper
* Lerner, Tranmer, Mowbray, and Hancean (2019). [**REM beyond dyads: relational hyperevent models for multi-actor interaction networks**](https://arxiv.org/abs/1912.07403). arXiv preprint [arXiv:1912.07403](https://arxiv.org/abs/1912.07403).

An application of directed RHEM to the analysis of virus transmission networks is published in
* Hâncean, Lerner, Perc, Ghita, Bunaciu, Stoica, and Mihaila (2021). [**The role of age in the spreading of COVID-19 across a social network in Bucharest**](https://doi.org/10.1093/comnet/cnab026). _Journal of Complex Networks_, 9(4). [https://doi.org/10.1093/comnet/cnab026](https://doi.org/10.1093/comnet/cnab026)