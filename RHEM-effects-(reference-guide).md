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

### Node-level attributes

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