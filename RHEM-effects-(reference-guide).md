This page provides an exhaustive list and discussion of RHEM effects available in eventnet starting from Version 1.0 **("eventnet one")**, currently available as the pre-release [eventnet-1.0-pre.jar](https://github.com/juergenlerner/eventnet/raw/master/jars/eventnet-1.0-pre.jar). We recommend that new users should first have a look at least at some of the more basic tutorials linked in the [eventnet wiki](https://github.com/juergenlerner/eventnet/wiki) and only then read this more formal reference guide.

Eventnet one (Version 1.0 or later) comes with three important changes.
* The functionality for dyadic relational event models (REM) and for relational hyperevent models (RHEM) is now provided in a single JAR file (`eventnet-1.0-pre.jar` or later).
* RHEM can now also be specified purely in the graphical user interface (GUI).
* RHEM effects have been completely reorganized. The number of different core types of RHEM statistics could be reduced but a more efficent use of the arguments of statistics actually provides a much larger variation of possible RHEM effects than in prior versions. Note that because of this reorganization, configuration files from versions prior to 1.0 will most likely no longer work with eventnet one. (Note, however, that the JAR files of prior versions are still available at [https://github.com/juergenlerner/eventnet/tree/master/jars](https://github.com/juergenlerner/eventnet/tree/master/jars).)

We recall that RHEM effects are specified via a combination of **event network attributes** (explicitly storing specific information about past events and/or exogenous variables) and **event network statistics** (which are the explanatory variables of RHEM and are defined as functions of attributes). There is only a relatively small number of different core types of attributes and statistics. These core types can give rise to a larger variety of RHEM effects by specifying the arguments of attributes and statistics. We start by giving an informal overview of the different effects and provide a more exhaustive discussion of all arguments further below.

## Overview of effects

The core types of RHEM effects for directed and undirected hyperevents are similar, although the undirected versions typically have fewer variations. In the type names introduced below `DHE` stands for "directed hyperedge" and `UHE` stands for "undirected hyperedge".

1. **Hyperedge size**  (typenames: `DHE_SIZE_STAT` and `UHE_SIZE_STAT`) gives the number of participating nodes. The directed version has an argument `endpoint` (which can be `SOURCE`, `TARGET`, or unspecified) to give the number of source nodes, target nodes, or the sum of the two, respectively.
2. **Node attribute statistics**  (typenames: `DHE_NODE_STAT` and `UHE_NODE_STAT`) gives a summary function of a specified node attribute over the participating nodes. Node attributes may be exogenous (such as "age") or endogenous (such as the number of prior events sent or received) and a specific value `na.value` indicates a missing value. There is a variety of summary functions ("aggregation functions) representing central tendencies (e.g., averages) or dispersion/heterogeneity (e.g., pairwise absolute differences or standard deviation) over the event participants. The directed version can specify an `endpoint` to aggregate values only over sources or targets.
3. **Repetition and reciprocation statistics (exact)**  (typenames: `DHE_REPETITION_STAT` and `UHE_REPETITION_STAT`) can test for the tendency to exactly repeat the participating nodes. For instance, a directed hyperevent could be explained by exact repetition if there is a prior event on exactly the same hyperedge. In contrast to the more lenient "subset repetition" discussed below, this requires that the prior and current event participants do not differ in a single source node or target node. The directed version has an argument `direction`, which can be used to specify repetition, reciprocation, or undirected repetition effects (see the extended discussion below) and an argument `endpoint` to test for repetition/reciprocation only among the sources or targets. Information on prior events is stored in a specified hyperedge attribute (see the extended discussion below).
4. **Subset repetition and subset reciprocation statistics**  (typenames: `DHE_SUB_REPETITION_STAT` and `UHE_SUB_REPETITION_STAT`) can test for the tendency to partially repeat the participating nodes. For instance, if a new event has five participating nodes and three of them have co-participated in an event before (possibly together with yet other participants), then the new event could be explained by subset repetition of order three. Subset repetition is a very versatile family of effects which often, empirically, have strong explanatory power in RHEM. For instance, it can represent effects dependent on node attributes, dyad attributes, or attributes on larger subsets of nodes, as well as activity or popularity effects. The many variations of subset repetition are explained in the extended discussion below.
5. **Triadic closure statistics**  (typenames: `DHE_CLOSURE_STAT` and `UHE_CLOSURE_STAT`) can test whether two actors, who have previously co-participated in events with the same "third" actor, are likely to jointly participate in future events themselves (thereby "closing" a triangle). The many variations of triadic closure are explained in the extended discussion below.
6. **Network (or "global") statistics**  (typenames: `DHE_NETWORK_STAT` and `UHE_NETWORK_STAT`) give global variables, such as indicators of specific time periods or the number of transpired events in the entire network.

## Event network attributes

Event network attributes represent the state of the network by recording selected, specified information on past events. Later RHEM effects are added to the model through hyperedge statistics that are functions of these attributes. Even though this page only discusses RHEM effects, the corresponding hyperedge statistics can be functions of node-level attributes, dyad-level attributes, network-level attributes, and/or hyperedge attributes. For instance, the probability that a group of actors constitutes the participant list of an event (that is, the nodes of a hyperedge) may depend on exogenous actor-level attributes, such as age or gender, which can be represented in eventnet through node-level attributes. 

In general, attributes of all classes can be exogenous (i.e., properties of actors, dyads, or hyperedges that are defined irrespective of any interaction events) or they can be endogenous (attributes depending on the history of past interaction events). Values for both types of attributes are provided to eventnet in a single input file - a CSV file typically having the columns "source", "target", "time", "type", "weight", and "event id" (see the introductory tutorials in the eventnet wiki).

### Common arguments for all attribute classes

Irrespective of their class (node, dyad, network, or hyperedge) and their specific type (see below), attribute specifications in eventnet have the following arguments.
* A list of **event responses** indicating which types of events in the input file cause an update of the attribute. Each event response has an **event type**, a specification of the initial **value** of the update (which is usually the **event weight**, or 1.0 if no column for event weights is given, but can also be a counter in one of five different **time scales**; choosing a time scale allows, for instance, to record the last event time of a node, dyad, network, or hyperedge), and a list of elementary **functions** (which can be empty) which are applied successively to the initial value before updating. (Event responses for node-level attributes can have a few more arguments, discussed below.)
* An **update type** which is either `INCREMENT_VALUE_BY` or `SET_VALUE_TO`. The first option (increment) specifies that update values are added to the previous value on the same element (node, dyad, network, or hyperedge) and the second option (set to) specifies that the new value of the attribute is set to the update value, irrespective of the previous value on the same element. (Note that all attributes assume by default the value 0.0 on elements that have never been updated.) Setting values to the given update value is often chosen for exogenously defined attributes (for instance, a node-level attribute names "smokes" taking the value 1.0 for smokers and 0.0 for non-smokers; another common example is an exogenous "at risk" indicator revealing which nodes could potentially participate in an event at a given point in time). Incrementing values allows, for instance, to count the cumulative number of prior events (of certain types) on nodes, dyads, networks, or hyperedges - or to record the cumulative weight of such events.
* An optional **decay** which is specified by a given **halflife** period, together with a given **time scale**. A decay means that the value of an attribute on a given element gets halved, whenever time advanced by one halflife period (note however, that the value might get updated in-between as a response to a new event). No decay means that attribute values remain constant until they get updated due to events.
* Optional **threshold** values specifying that attribute values get set to 0.0 if they drop below (or rise above) the given threshold. These settings can be relevant for attributes that have a decay in two scenarios. First, to save computers' memory/space when processing very large event networks. Second, (a rare and more sophisticated use) to introduce attributes with sharp decays, for instance, attributes assigning the value zero only to the single dyad that experienced the last event in the entire network (at any given moment in time).

### Node-level attributes

Node-level attributes can be used in the specification of RHEM in three different ways. (1) In **node attribute statistics** which are defined as summary statistics of attribute values over the nodes participating in a hyperevent. (2) To let node properties moderate the effect of "common neighbors" in **hyperedge closure statistics**. (3) To specify which nodes are **at risk** of participating in an event at a given point in time. The third usage applies when defining **observations**, the other two usage scenarios apply in the specification of hyperedge statistics (see below). The first usage scenario could even be replaced by specifying **hyperedge subset repetition statistics** on appropriate hyperedge attributes (note that a hyperedge may also contain just one node so that a hyperedge attribute could mimick a node-level attribute; see further explanation below).

There are two types of node-level attributes in eventnet.
* `DEFAULT_NODE_LEVEL_ATTRIBUTE` can update values on the source $i$, the target $j$, or both due to an event on the dyad $(i,j)$.

### Dyad-level attributes

### Network-level attributes

### Hyperedge attributes

## RHEM statistics

The core types of RHEM effects for directed and undirected hyperevents are similar, although the undirected versions typically have fewer variations. Effects in directed RHEM are specified via statistics assigning values to directed hyperevents $(t,[i_1,\dots,i_k],[j_1,\dots,j_{\ell}])$, where $t$ is the time of the event, $[i_1,\dots,i_k]$ is the set of $k$ source nodes, and $[j_1,\dots,j_{\ell}]$ is the set of $\ell$ target nodes. Effects in undirected RHEM are specified via statistics assigning values to undirected hyperevents $(t,[i_1,\dots,i_k])$, where $t$ is the time of the event and $[i_1,\dots,i_k]$ is the set of $k$ participating nodes. In the type names introduced below `DHE` stands for "directed hyperedge" and `UHE` stands for "undirected hyperedge".

### Hyperedge size

### Node attribute statistics

### Exact repetition (and exact reciprocation)

### Subset repetition (and subset reciprocation)

### Triadic closure

### Network (global) statistics