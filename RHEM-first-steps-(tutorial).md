Relational hyperevent models **(RHEM)** are models for events involving any number of actors or nodes, such as meetings, co-authoring, multi-cast communication (e.g., email), or citation networks. While relational event models (REM) are mostly for events involving exactly two nodes (for instance, one person making a phone call to another person), RHEM can model events that involve a varying and unrestricted number of nodes. This tutorial applies to eventnet Version 1.0 or later. (Note that prior to that version, the functionality for RHEM was separate from eventnet for dyadic REM.)

As an example, using the illustrating data from this tutorial (see the detailed data description below), the image below displays the participants of meeting event number seven in red (circles represent actors, square nodes represent past meeting events). 

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/DGG_2mode_07.png" width="800px" alt="participants of Event 7 embedded in the network of past events" />

RHEM seek to estimate patterns in such multi-actor event data that might explain, for instance, why is Event 7 co-attended by Evelyn, Theresa, Laura, Frances, Brenda, and Charlotte - rather than by any other combination of actors. A possible explanation is that event attendees of Event 7 partially repeat the participant list of a previous event (Event 2). Thus, these actors already have co-attended an event and might be more likely to do so again. Indeed, RHEM models estimated in this tutorial will rank the probability of the observed participant list of Event 7 far above most alternative participant lists that potentially could have co-attended an event, but did not.

Dyadic events are associated with the edges of a graph, where every edge connects exactly two nodes. Generalizing graphs, a **hypergraph** contains **hyperedges** which are sets of nodes of any size, not restricted to just two nodes. Thus, relational hyperevents are events associated with hyperedges. Examples of such relational hyperevents include the following.
* Meetings among any number of participants;
* scientific papers written by any number of authors (co-author networks) or, more generally, teams of any size tackling given tasks or projects;
* persons sending emails to any number of recipients or, more generally, multicast communication
* scientific papers citing any number of other papers; similarly: patents citing other patents
* infected persons transmitting a virus to any number of other persons
* international treaties signed by varying numbers of countries; similarly: militarized disputes among any number of countries

Note that the examples given above include undirected hyperevents (meetings, co-authoring, team work, treaties) and directed hyperevents (multicast communication, citation networks, transmission networks) in which there is a distinction between senders (sources of the event) and receivers (targets of the event). This tutorial illustrates the use of eventnet to analyze a network of meeting events with **undirected RHEM**. It assumes basic knowledge about eventnet for dyadic events; see for instance the [first-steps tutorial](First-steps-(tutorial)) or [basic tutorial](Basic-tutorial). (A tutorial for directed RHEM is given in the [tutorial for directed multicast interaction networks](https://github.com/juergenlerner/eventnet/wiki/Directed-RHEM-for-multicast-interaction-(tutorial)).)

## References

RHEM for meeting events from contact diaries are proposed in
* Lerner, Lomi, Mowbray, Rollings, and Tranmer (2021). [**Dynamic network analysis of contact diaries.**](https://doi.org/10.1016/j.socnet.2021.04.001) _Social Networks_, 66:224-236. ([DOI: 10.1016/j.socnet.2021.04.001](https://doi.org/10.1016/j.socnet.2021.04.001))

A more general view of RHEM, including undirected and directed hyperevents, is given in the non peer-reviewed paper
* Lerner, Tranmer, Mowbray, and Hancean (2019). [**REM beyond dyads: relational hyperevent models for multi-actor interaction networks**](https://arxiv.org/abs/1912.07403). arXiv preprint [arXiv:1912.07403](https://arxiv.org/abs/1912.07403).

Most related with the illustrating analysis of this tutorial is the following paper.
* Jürgen Lerner and Alessandro Lomi: [A dynamic model for the mutual constitution of individuals and events](https://doi.org/10.1093/comnet/cnac004). Journal of Complex Networks, 10(2):cnac004, 2022. [https://doi.org/10.1093/comnet/cnac004](https://doi.org/10.1093/comnet/cnac004). The Supporting Information can be found in [lerner_and_lomi_SI.pdf](https://github.com/juergenlerner/eventnet/raw/master/data/dgg/lerner_and_lomi_SI.pdf).

## Getting started

To follow the steps in this tutorial, download the latest version (i.e., the file with the highest version number) of `eventnet-x.y.jar` from the [list of JAR files](https://github.com/juergenlerner/eventnet/tree/master/jars). (Note that the files `eventnet-x.y-src.jar` contain source files which are only relevant if you want to see or modify the java code; to apply eventnet you need the executable JAR file, without "src" in its filename.) Moreover, the **replication data** ("Southern Women Data" from Davis, Gardner, and Gardner, 1941) is in the file "DGG.csv" [linked from here](https://github.com/juergenlerner/eventnet/tree/master/data/dgg) and the configuration for eventnet is in "dgg.config.txt" linked from the same page.

Recall that eventnet configurations can be created via the eventnet graphical user interface (GUI), and then they can be saved to configuration files, or configurations can be created "by hand", directly editing the XML code in configuration files. This tutorial illustrates how to specify a configuration via the GUI. (Note that this is possible for RHEM only starting from `eventnet-1.0.jar`.) Once a RHEM configuration has been prepared, it can be executed from within the GUI of eventnet or from a command line. For processing from the GUI, open eventnet by double-clicking on the JAR file; choose `file --> merge into current configuration`; select and open the configuration file; possibly check the options in the first three tabs; and click the `process` button. For executing a configuration in a file `dgg.config.txt` from a command line type, e.g., `java -jar eventnet-1.0.jar dgg.config.txt` or `java -Xmx16g -jar eventnet-1.0.jar dgg.config.txt` to execute with increased memory, etc. You can execute the example configuration in `dgg.config.txt` without any changes to that file, if the data file `DGG.csv` is in the same directory from which the JAR file is executed (if it is not, see the explanation below).

Recall that there is a [troubleshooting help page](https://github.com/juergenlerner/eventnet/wiki/Troubleshooting-(help)), which lists some common problems and tries to come up with solutions.

## Structure of the input data for RHEM

Relational hyperevents can have a varying and unrestricted number of participants. Therefore, since CSV files are conveniently given with a fixed number of columns, one single hyperevent has to be given in several rows, listing its participants one by one. Consider the following example taken from the file `DGG.csv`
``` CSV
event_index_chronologic,event_index_dgg,time,participant,event_type
...
1,11,1936/2/23,Nora,event
1,11,1936/2/23,Helen,event
1,11,1936/2/23,Olivia,event
1,11,1936/2/23,Flora,event
2,5,1936/2/25,Evelyn,event
2,5,1936/2/25,Laura,event
...
```
The first event (labeled with the string `1` in the column `event_index_chronologic`) takes place on February 23, 1936 (`1936/2/23`) and has the four participants Nora, Helen, Olivia, and Flora, given in four different rows of the table. From the second event (taking place on February 25), the snippet above lists two participants, Evelyn and Laura (the second event has more participants, see the full file, which are not given in this example for brevity). Thus, in general, an undirected hyperevent with _k_ participants is given in _k_ different rows of the table, listing its participants one by one. The table needs to provide a column indicating which rows belong to the same event and when does a new event start. In the example above, this "event interval id" is given by the column `event_index_chronologic`: consecutive rows with the same id belong to the same event; a new event starts whenever the id changes. Instead of `event_index_chronologic` we could also have used `event_index_dgg` (i.e., the event index chosen by Davis, Gardner, and Gardner, which is not chronologic), or - since event time is unique in the DGG data - we could also have used the `time` column to indicate which rows belong to the same event. This latter option would not work in hyperevent data in which several different events have the same time stamp, in which case one would need to provide the event id in a different column (as in the example given above).

Besides the rows in the input file that list the participants of the actual events, the example data file `DGG.csv` contains further rows that define the set of actors that could potentially be event participants. A RHEM compares the actual list of participants with sets of actors that could potentially have constituted the participant list of an event (but did not). To construct these "non events", eventnet needs the information who could potentially participate in an event at which point in time. This can be done for instance as in the following snippet from `DGG.csv`.
``` CSV
event_index_chronologic,event_index_dgg,time,participant,event_type
0,0,1936/1/1,Evelyn,add_actor
0,0,1936/1/1,Laura,add_actor
0,0,1936/1/1,Theresa,add_actor
...
0,0,1936/1/1,Olivia,add_actor
0,0,1936/1/1,Flora,add_actor
1,11,1936/2/23,Nora,event
1,11,1936/2/23,Helen,event
...
```
The snipped above shows a "dummy hyperevent" (index `0`) with 18 participants (five of which are shown above). The time stamp of this dummy event has to be before the first actual event, since all 18 actors could participate in events throughout the observation period. (In a more general setting with a time-varying risk set, some actors could join or leave at different times.) The dummy event is labeled with a different event type (`add_actor`) than the actual meeting events (`event`) that we want to model. (The value of the event type is not interpreted in any way; instead of "add_actor" we could also have used "dummy" or "X" or any other string.) The last two rows in the example list the first two participants of the first event. 

## RHEM configurations (general)

Eventnet configurations specify what the software should do with the input data. Configurations for RHEM, processed with eventnet, are in the first three parts ("files", "events", and "time") almost identical with the configurations for eventnet for dyadic events. The only crucial distinction is that in the "events" part, configurations for hyperevents necessarily have to map the event component `EVENT_INTERVAL_ID` to a column in the input file. As explained above, the values in this component specify which rows "belong" to the same event and when does a new event start. The three remaining parts of the configuration ("attributes", "statistics", and "observations") are very different for RHEM than for dyadic events. All parts of the configuration are explained in more detail in the following based on the example configuration `dgg.config.txt`, giving emphasis on aspects that are different for hyperevents. We assume familiarity with eventnet configurations for dyadic events (see for instance the [first-steps tutorial](First-steps-(tutorial)) or [basic tutorial](Basic-tutorial)).

## RHEM configurations (files, events, and time)

In the **files tab** (see below) you can specify the input directory and input file(s), e.g., `DGG.csv`, CSV settings, such as the cell delimiter (`COMMA`) and the output directory. 

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/DGG_tutorial_files_tab.png" width="600px" alt="files tab" />

The **events tab** tells which event component can be found in which column of the CSV file; see the following screenshot.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/DGG_tutorial_events_tab.png" width="600px" alt="events tab" />

As indicated above, the only aspect of this part of the configuration that is different for hyperevents, than for dyadic events, is that the component `EVENT_INTERVAL_ID` has to be mapped to the column specifying which rows belong to the same event (in our example it is the column `event_index_chronologic` - but `time` would do as well since in this example, event times are unique). The event participants (the identifiers of the nodes that are part of the event's hyperedge) are given in the column `participant` to which we map the components `SOURCE` and `TARGET`. It may seem counterintuitive that undirected hyperevents should have sources or targets (actually they don't; all participants of one hyperevent are treated equally). This somewhat unfortunate naming just appears because the same software can also be used for directed hyperevents (or directed dyadic events) in which there is a distinction between sources and targets. So, for specifying undirected hyperevents we just map the `SOURCE` and `TARGET` to the same column (`participant`). Further down in the events tab it is declared that we analyze a one-mode network. (Actually, only directed hyperevents can be multi-mode where sources and targets are from different sets.) As explained above in our file we have two event types (`event` and `add_actor`), both of which have to admit loops (since sources and targets are identical). Another event component that is in frequent use (but not used in this example) is `WEIGHT`. As for dyadic events, an event weight is a numeric value associated with a given event. An example of an event weight for meeting events would be "duration"; for co-authoring events (i.e., published papers) the number of citations of the paper would be another example for the weight component.

The settings in the **time tab** are specified as shown below.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/DGG_tutorial_time_tab.png" width="600px" alt="time tab" />

It is declared that time is given in date strings following the pattern `yyyy/MM/dd` (four digits for the year, followed by a slash, followed by up to two digits for the month, followed by a slash, followed by up to two digits for the day). See [https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html) for an exhaustive explanation of date format patterns. The value of the field `interval.type` declares which events are considered as simultaneous. In this case events with the same event time (i.e., events that happen on the same day) are considered simultaneous. Note, however, that in this example data there are no different events happening on the same day, so that setting `interval.type` to `EVENT_INTERVAL` would specify the identical model.

## RHEM configurations (attributes)

Attributes record essential information of past events. The set of all attributes represent the state of the network at any time and future events are distributed conditionally on this state. In eventnet, attributes can be specified for nodes, dyads (pairs of nodes), for the entire network (global attributes), or for hyperedges (i.e., sets of nodes) of any size. For instance, a hyperedge attribute can assign a different value to the set `{Nora, Helen, Olivia}` than to `{Nora, Helen, Flora}`. Attributes for directed hyperedges, that have a set of source nodes and a set of target nodes, are explained in [another tutorial](https://github.com/juergenlerner/eventnet/wiki/Directed-RHEM-for-multicast-interaction-(tutorial)). All attributes that can be used to specify RHEM are exhaustively listed and discussed in the [reference guide on RHEM effects](https://github.com/juergenlerner/eventnet/wiki/RHEM-effects-(reference-guide)). Here, in this tutorial, we discuss only those needed for the given case study.

In the example configuration we have three different attributes: a binary node-level attribute, a hyperedge attribute, and a dyad-level attribute (see below).

**Node-level attribute: at_risk**

The node-level attribute `at_risk` is defined as a function of events of type `add_actor` by the snippet below. This attribute indicates when an actor can potentially participate in an event - information that is later used in the definition of the risk set when specifying observations. (In our example, all 18 actors can participate from the beginning to the end of the observation.) The screenshot below shows the upper part of the _create attribute dialog_ for this attribute.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/DGG_tutorial_attribute_dialog_at_risk_upper.png" width="600px" alt="attribute dialog upper part" />

The attribute `at_risk` is a node-level attribute of type `DEFAULT_NODE_LEVEL_ATTRIBUTE`. (This is the type for node-level attributes used in the vast majority of applications.) The update type is `SET_VALUE_TO`, which means that values of this attribute are set to (rather than incremented by) the values of events specified in the CSV file. (There are several other possible settings, specifying a decay, threshold values, or other, none of which is used in this example.) Which event types cause an update of this attribute is specified by defining an event response by clicking on the button **add event type** at the bottom. This opens the dialog shown below.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/DGG_tutorial_add_event_response_at_risk.png" width="500px" alt="add event response dialog" />

It is specified that the `at risk` attribute gets updated as a response to events of type `add_actor`. The initial value for the update is the event `WEIGHT` (rather than an indicator of time), which is by default equal to `1.0` for events without a specified weight. This initial value gets transformed by the function `CONSTANT` setting the value to `1.0`. Obviously, this function is not needed here since the initial value is already `1.0`. However, this demonstrates how possible events of type `remove_actor` could set the value of the `at_risk` attribute to `0.0`, namely by specifying an event response of which the update value is defined by the function `CONSTANT` with parameter `0.0`. This mechanism could be used to manage a risk set that is changing over time. The **direction** set to `OUT` means that the source node of the event has its value updated. Since the `add_actor` events are given as loops with source equal to target, setting the direction to `IN` would be equivalent. Settings further down in the dialog are not needed in this example. After clicking on the **set** button, the event response is added to the attribute definition, which is shown as follows.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/DGG_tutorial_attribute_dialog_at_risk_lower.png" width="600px" alt="attribute dialog lower part" />

**Hyperedge attribute: prior_events**

The attribute `prior_events` assigns values to undirected hyperedges (attribute class is `UNDIR_HYPER_LEVEL` and the attribute type is `DEFAULT_UHE_ATTRIBUTE`, which is the usual attribute type for undirected hyperedges in the vast majority of cases). For each hyperedge _h_ and each point in time _t_, the attribute counts the number of past events (that is, events that happend strictly before _t_) and whose set of participants are exactly the members of _h_.  This attribute is specified as shown in the following dialog.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/DGG_tutorial_attribute_dialog_prior_events_upper.png" width="600px" alt="attribute dialog upper part" />

Besides having a different attribute class and type than the node-level attribute `at_risk`, the hyperedge attribute `prior_events` has the update type `INCREMENT_VALUE_BY`, which means that the update value defined in an event response gets added to the current attribute value on the same hyperedge. This results in counting the number of events on hyperedges. Settings in the event response dialog are very similar to those for the `at_risk` attribute - the important difference being that `prior_events` respond to events of type `event`. 

To provide an example of the functioning of this attribute, right after the first event
```
1,11,1936/2/23,Nora,event
1,11,1936/2/23,Helen,event
1,11,1936/2/23,Olivia,event
1,11,1936/2/23,Flora,event
```
that is on February 23, 1936 at midnight (24:00), the value of `prior_events` on the hyperedge `{Nora, Helen, Olivia, Flora}` jumps from zero to one - and stays there since this event is never exactly repeated (the number of repeated events on the same hyperedge would be added up). Hyperedge attributes can also have a time decay - similar to all other classes of attributes, compare [this tutorial](https://github.com/juergenlerner/eventnet/wiki/Structural-balance-(tutorial)) - which could be used to let events that happened in the more distant past have a weaker influence on current new events. 

**Dyad-level attribute: prior_events_dyadic**

The dyad-level attribute `prior_events_dyadic` records for each pair of actors (in both directions), the number of previous events in which both jointly participated (possibly together with further members). The specification of this attribute can be done as shown below. The attribute class is `DYAD_LEVEL`, the attribute type is `DYAD_LEVEL_ATTRIBUTE_FROM_UHE` (that is, a dyad-level attribute that is updated due to undirected hyperedges), all other settings - including the event response to events of type `event` - is exactly as for the hyperedge attribute `prior_events`.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/DGG_tutorial_attribute_dialog_prior_events_dyadic_upper.png" width="600px" alt="attribute dialog upper part" />

This attribute may seem unnecessary since the information on (co-)participation in past events is already recorded in the hyperedge attribute `prior_events`. (It is even the case that `prior_events_dyadic` entails an information loss since in some cases it cannot be reconstructed which hyperevents led to given values of the dyadic attribute.) Moreover, the dyadic representation uses more memory than the hyperedge representation. The purpose of `prior_events_dyadic` is purely for computational efficiency, as some hyperedge statistics (mostly the "closure" statistics) can be more efficiently computed, given the dyadic information. 

## RHEM configurations (statistics)

Hyperedge statistics assign values to hyperedges and are the explanatory variables that may explain why the next event more likely happens on one hyperedge than on another. Hyperedge statistics can be functions of attributes (which might be, depending on the type of the statistic, node-level, dyad-level, hyperedge-level, or network-level attributes) and therefore they can be functions of past events. The values of hyperedge statistics are computed for all hyperedges of observed events - but also for all (possibly: sampled) non-event hyperedges from the risk set. In the example configuration for the DGG data, there are five hyperedge statistics: event size, closure, and subset repetition of order one, two, and three. Statistics are defined in the **statistics tab** by clicking on the **create statistic** button or by clicking on the **edit copy** button of a similar statistic (if there is any).

**Event size**

The hyperedge statistic `event_size` merely computes the size of the hyperedge (that is, the number of event participants) and is specified in the **statistics dialog** as follows. The class of the statistic is `UHE` ("undirected hyperedge") and its type name is `UHE_SIZE_STAT`. This statistic does not have any other specific settings.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/DGG_tutorial_statistics_dialog_size.png" width="500px" alt="statistics dialog" />

The size statistic is relevant if the event hyperedge and the matched non-event hyperedges not all have the same size ("unconstrained risk set"; see below), since typically the size of a set of actors (i.e., the number of its members) has a large impact on the probability that this set constitutes the participant list of an event.

**Triadic closure**

The `closure` statistic computes to what extent the members of a hyperedge have prior events with common third actors. See [Lerner et al. (2021)](https://doi.org/10.1016/j.socnet.2021.04.001) for the definition and an illustration of this statistic. All arguments to define variants of the closure statistic are exhaustively discussed in the [reference guide on RHEM effects](https://github.com/juergenlerner/eventnet/wiki/RHEM-effects-(reference-guide)#triadic-closure).

For this case study, the upper part of the _create statistic dialog_ can be specified as shown below. The closure statistic iterates over all pairs of participants of a hyperedge and for each pair $(i,j)$ it computes the values of two paths $i-i'-j$ over "third actors" $i'$. The name of a dyad-level attribute specifying the value of the "first dyad", connecting the source $i$ with the third actor $i'$, is selected in **dyad attribute 1** (in the current configuration there is just one dyad-level attribute available, namely `prior_events_dyadic`); the direction set to `OUT` means that the directed dyad from the source $i$ to the third actor $i'$ is evaluated. (Since the dyad-level attribute `prior_events_dyadic` results from undirected hyperevents, choosing the direction `IN` wouldn't make any difference in this particular case.) Likewise, the attribute for the "second dyad" from the target $j$ to the third node $i'$ is set in **dyad attribute 2**.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/DGG_tutorial_statistics_dialog_closure_upper.png" width="500px" alt="statistics dialog" />

At the bottom of the _create statistic dialog_ (see below) one can specify how to combine the values of the two concatenated dyads $(i,i')$ and $(j,i')$; in this case, we take the minimum (`MIN`) of these two values (an alternative would be `PRODUCT`). Moreover, one can specify how to combine the values of "parallel" two paths $i-i'-j$, $i-i''-j$, over different third actors $i',i''$, etc. In this case we add up these values (`SUM`); an alternative would be to take the maximum (`MAX`). Finally, it can be specified how to aggregate the values over the different pairs of participants $(i,j)$ of this hyperedge. The default, which is also chosen here, is to take their mean value (`AVERAGE`). Other options are discussed in the reference guide linked above.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/DGG_tutorial_statistics_dialog_closure_lower.png" width="500px" alt="statistics dialog" />

**Subset repetition / partial repetition**

Finally, subset repetition is a family of statistics measuring to what extent subsets of actors have previous joint events. These statistics can model whether there is a tendency for partial repetition of participant lists. See [Lerner et al. (2021)](https://doi.org/10.1016/j.socnet.2021.04.001) for the precise definition and an illustration of these statistics. In the example configuration there are three statistics for subset repetition of order one (`individual_activity`), two (`dyadic_shared_activity`), and three (`triadic_shared_activity`).

The screenshot below shows how to specify the statistic `individual_activity`. It is a statistic of type `UHE_SUB_REPETITION_STAT`, considering previous interaction stored in the **hyperedge attribute** `prior_events`. The **hyperedge size** of this statistic is `1`, meaning that the statistic considers previous event attendance of individual members of this hyperedge. The two other statistics, `dyadic_shared_activity` and `triadic_shared_activity` are almost identical to `individual_activity` (one can conveniently use the button **edit copy**), where the only difference is the hyperedge size, being `2` or `3`, respectively. At the bottom of the _create statistic dialog_ one can set the **aggregation function** to `AVERAGE` (which, however, is the default setting anyway), meaning that individual prior event attendance is averaged over the participants of this hyperedge. Alternatives, e.g., considering the heterogeneity of participants in this aspect, are discussed in the [reference guide on RHEM effects](https://github.com/juergenlerner/eventnet/wiki/RHEM-effects-(reference-guide)#undirected-subset-repetition).

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/DGG_tutorial_statistics_dialog_individual_activity.png" width="500px" alt="statistics dialog" />

The statistic `individual_activity` computes the average number of past events over all members of the hyperedge. Thus, for this statistic it does not matter whether these past events have been attended jointly or individually by those actors. It is just a measure for the past activity (i.e., number of past events) of individual. In contrast, `dyadic_joint_activity` computes the average number of past **joint** events over all dyads (pairs of actors) in the hyperedge. Thus, it is a measure for past shared activity of dyads. The statistic `triadic_shared_activity` considers past events jointly attended by subsets of three actors. There is no strict limit regarding the order of subset repetition that can be included in a RHEM (although the statistic will be necessarily zero if the order exceeds the size of all past events). However, in a small dataset (as the DGG data used in this example) there are not enough observations to separate the parameters, if too many subset repetition statistics are included - as we will see when we fit models below.

Eventnet implements yet other statistics for hyperevents than those listed above. Of particular relevance is the repetition statistic (exact repetition of the participant list of hyperevents) as well as various statistics based on actor covariates and statistics for directed hyperevents which will be presented in other tutorials.

## RHEM configurations (observations)

Finally, observations specify which hyperedges are considered in the analysis by imposing conditions on events and by specifying the risk set, that is the set of hyperedges that could potentially constitute the participant lists of events. The example configuration for the DGG data specifies two observations, the first conditioning on the size of observed events, the second considering the unconstrained risk set.

The two screenshots below show how to specify the conditional-size observation. This observation is named `EVENTS_CONDITIONAL_SIZE` and has the type `COND_SIZE_UHE_OBS`. It considers events that have the type `event` (not the other event type `add_actor`) and - notably - unchecks the box **apply case-control sampling**, which is very uncommon and only possible because of the small data size (see below). Further down in the dialog it is specified that actors, to be eligible members of the non-event hyperedges, need to have a non-zero value on the attribute `at_risk`.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/DGG_tutorial_obs_cond_size_upper.png" width="600px" alt="observations dialog" />

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/DGG_tutorial_obs_cond_size_lower.png" width="600px" alt="observations dialog" />

Both observations require that events can only include actors that are non zero on the node-level attribute `at.risk` (see its definition above). Moreover, both observations seek to explain events of type `event` (recall that the other event type in the input data is `add_actor` which does not label meeting events but dummy events used to put the actors into the risk set). The only difference between the two observations is that the first compares every observed hyperevent with all non-event hyperedges of the same size, while the second observation compares every observed hyperevent with all hyperedges (of any size). See See [Lerner et al. (2021)](https://doi.org/10.1016/j.socnet.2021.04.001) for a more detailed discussion on conditional-size RHEM. 

Remarkably, none of the two observations applies sampling from the risk set. We emphasize that is is an absolute exception for RHEM and it is only possible to specify RHEm without sampling since the example data is so small (18 actors connected by 14 events). In general, the size of the risk set grows exponentially in the number of actors. For 18 actors we get about a quarter of a million different hyperedges, which is still manageable. For 20 actors we would get already more than a million different hyperedges and for 30 actors the size of the risk set would exceed one billion. Besides computational inefficiency there is also no point considering so many non-events for each event. The typical approach for all but the smallest networks is to compare observed events with only a sample of non-events from the risk set, an approach called case-control sampling (see [this tutorial](https://github.com/juergenlerner/eventnet/wiki/Large-event-networks-(tutorial)) for more on this approach). A RHEM observation with case-control sampling could be specified as follows
``` XML
  <observation name="EVENTS_CONDITIONAL_SIZE" type="CONDITIONAL_SIZE_UNDIR_HYPEREDGE_OBSERVATION" 
               node.is.non.zero.on.attr="at.risk" apply.case.control.sampling="true" 
               number.of.non.events="100" non.events.are.per.observed.event="true" >
    <consider.event.type name="event"/>
  </observation>
```
which would randomly sample 100 non-events for each observed event. Yet, the example configuration for the DGG data does not apply sampling. Due to the millions of non-events, the computation will take a few minutes - but not much more.

Once a configuration for eventnet has been created, it can be executed as described [above ("Getting started")](https://github.com/juergenlerner/eventnet/wiki/RHEM-first-steps-(tutorial)#getting-started). This will produce two CSV tables in the output directory that can be analyzed with standard statistical software for event data, as described in the remaining section with the R package **survival**.

Recall that there is a [troubleshooting help page](https://github.com/juergenlerner/eventnet/wiki/Troubleshooting-(help)), which lists some common problems and tries to come up with solutions.


## Fitting RHEM with R

Once the statistics table/s has/have been computed by eventnet, RHEM parameters can be estimated with standard statistical software for event data. In the following we use the **survival** package in the [R software for statistical computing](https://cran.r-project.org/).

First we attach the library `survival` which contains the function `coxph` to fit Cox Proportional Hazard models (the library has to be installed first which has to be done only once for a given R installation). The library `texreg` is not necessary - but provides functions to display parameter tables conveniently.
``` R
## uncomment if packages have to be installed
#install.packages("survival")
#install.packages("texreg")

## package for survial analysis
library(survival)

## package for nice formatting of parameter tables
library(texreg)
```
We then read the table for the **conditional-size RHEM** and fit the model via the `coxph` function. In conditional-size RHEM an observed hyperevent is only compared to non-event hyperedges of the same size. For instance, if the first events contains the four actors Nora, Helen, Olivia, and Flora, then the model effectively seeks to explain why this event happend on the hyperedge `{Nora, Helen, Olivia, Flora}` but not on the alternative hyperedges (possible alternative participant lists for the first event) `{Nora, Helen, Olivia, Ruth}`, `{Nora, Helen, Laura, Ruth}`, etc. Thus, the hyperedge of the observed event is compared with all `choose(18,4)=3,060` subsets of size four of the 18 actors. Conditional-size RHEM can be interpreted in the way that actors compete for participation in events. For instance, Flora is more likely than Ruth to co-participate in an event with Nora, Helen, and Olivia, etc. 

Conditional-size RHEM are fitted to the DGG data with the following code.
``` R
## set the working directory (adapt the directory path)
setwd("<eventnet output directory>")

## read the events from the conditional-size RHEM
events.cond <- read.csv("DGG_EVENTS_CONDITIONAL_SIZE.csv")

## fit the RHEM 
model.cond.size <- coxph(Surv(time = rep(1,dim(events.cond)[1]), event = events.cond$IS_OBSERVED) ~ 
                      individual.activity 
                    + dyadic.shared.activity 
                    + triadic.shared.activity 
                    + closure
                    + strata(TIME)
                    , data = events.cond)
print(summary(model.cond.size))
```
The response variable of the CoxPH model is a `Surv` object: `Surv(time = rep(1,dim(events.cond)[1]), event = events.cond$IS_OBSERVED)`. The argument `event` is set to the binary variable `IS_OBSERVED` which indicates whether the respective row in the table corresponds to one of the 14 events in our data (value equal to one) or to one of the non-event hyperedges (value equal to zero). The argument `time` gives the so-called "follow-up time" (how long have individuals been observed until they either experience the event or get censored). This argument matters only very little for RHEM fitted with `coxph` since the "follow-up time" for each observed event is equal to all its associated non-events (all those hyperedges are "observed" starting from the time of the last event until the time of this observed event) and, thus, can all be assigned the same value. Since a `coxph` model does not estimate the "baseline intensity" but only the relative increase, it does not matter whether this value is one (as in the example above) or any other value. 

The right-hand side of the formula lists the names of the statistics that we want to include in the model (sub-models can be specified by dropping one or several of those names) and it contains the important argument `strata(TIME)`. The `strata` argument tells the `coxph` function which events are matched with which non-event hyperedges. In this case events and non-events are matched if they have the same time stamp. In general, the matching variable (`TIME` in this example) is typically the same as the variable defining which events are considered as simultaneous which has been done by the argument `interval.type="TIME"` when specifying the time settings in the eventnet configuration (see above). 

Fitting RHEM with unconstrained risk set (that is, comparing an observed event with all subsets of actors of any size) is very similar. The only two differences are that we read the table from a different file and that we additionally include the explanatory variable `event.size` (the latter cannot be  included in conditional-size models since the size of every observed event matches the size of all of its associated non-events).
``` R
## read the events from the unconstrained-size RHEM
events.unconstr <- read.csv("DGG_EVENTS_UNCONSTRAINED_SIZE.csv")

## fit the RHEM 
model.unconstr <- coxph(Surv(time = rep(1,dim(events.unconstr)[1]), event = events.unconstr$IS_OBSERVED) ~ 
                          event.size
                        + individual.activity 
                        + dyadic.shared.activity 
                        + triadic.shared.activity 
                        + closure
                        + strata(TIME)
                        , data = events.unconstr)
print(summary(model.unconstr))
```
Finally, we print the parameters, standard errors, and significance levels of the two models side by side.
``` R
# display model parameters in one table
screenreg(list(model.cond.size, model.unconstr), single.row = TRUE, 
          digits = 2, stars = c(0.001, 0.01,0.05,0.1),
          custom.model.names = c("conditional-size", "unconstrained"),
          include.rsquared = FALSE, include.maxrs = FALSE, include.missings = FALSE,
          include.zph = FALSE)
```
This produces the following output.
``` R
=================================================================
                         conditional-size    unconstrained       
-----------------------------------------------------------------
individual.activity          -4.11 (1.76) *       -2.64 (1.10) * 
dyadic.shared.activity        8.33 (3.67) *        4.52 (1.54) **
triadic.shared.activity      -0.68 (2.17)          1.41 (1.01)   
closure                      -0.52 (0.26) *       -0.37 (0.21) . 
event.size                                        -0.21 (0.15)   
-----------------------------------------------------------------
AIC                         210.45               284.15          
Num. events                  14                   14             
Num. obs.                207978              3670016             
=================================================================
*** p < 0.001, ** p < 0.01, * p < 0.05, . p < 0.1
```
In this case the findings from the conditional-size RHEM are qualitatively very similar to those of the RHEM with unconstrained risk set. (This, however, is rather rare and is probably due to the fact that events involving about half of the actors, that is, events with about nine participants, are rather normal in the DGG data. In larger networks, small events will typically be strongly over-represented. In general, [Lerner et al. (2021)](https://doi.org/10.1016/j.socnet.2021.04.001) recommend to use conditional-size RHEM - although the issue is certainly far from being settled.)

Concretely, we find that `individual.activity` is associated with a significantly negative parameters. This finding has to be interpreted together with the positive parameter of `dyadic.shared.activity`. If a group of actors has a history of prior joint events (such as `{Nora, Helen, Olivia, Flora}` after the first event), then they become more inclined to co-participate in future events with members of that group - but they become less inclined to co-participate in future events with actors with which they do not have a history of joint event attendance. This re-inforcement of dense groups agrees with a qualitative, visual analysis of the data (see for instance the visualization of the evolving network linked from [https://github.com/juergenlerner/eventnet/tree/master/data/dgg](https://github.com/juergenlerner/eventnet/tree/master/data/dgg)) which suggests that participant lists of events are often partially repeated and that the whole network leads to the formation of two dense groups (although with blurred boundaries). The parameter of `triadic.shared.activity` is not significantly different from zero - a finding which is probably due to the small number of events.

The parameter associated with `closure` is significantly negative (although only significant at the 10% level in the unconstrained RHEM). As discussed in  [Lerner et al. (2021)](https://doi.org/10.1016/j.socnet.2021.04.001), negative closure together with a positive effect of prior shared events can explain the emergence of overlapping, dense groups that do not merge over time. (In contrast, positive closure would imply that overlapping groups have a tendency to merge.)

## Complementary descriptive analysis

Besides the RHEM parameter estimates we can analyze the DGG data - or RHEM models fitted to it - with a variety of descriptive analysis or visualization techniques. Dynamic network visualizations are provided at the [DGG data page](https://github.com/juergenlerner/eventnet/tree/master/data/dgg) and show how the participants of the next event are located in the network of past events.

Additionally statistical graphics display how the various RHEM statistics (e.g., dyadic.shared.activity or closure) or the predicted event rate implied by the model are distributed over the space of possible participant lists (non-event hyperedges) and how the values of the observed event relate to this distribution. The graphics display historgrams (gray bars) of the respective distribution and show the value of the observed event in this histogram as a red vertical line (the black dashed line represents the mean of the distribution). These graphics can be generated by the following R code snippets.

First, set the working directory to the output directory of eventnet, fit the model, and compute the implied predicted event rate.
``` R
library(survival)
# adapt
setwd("<output directory of eventnet>")

events <- read.csv("DGG_EVENTS_CONDITIONAL_SIZE.csv")

## fit model with best AIC (without triadic.shared.activity)
model.best <- coxph(Surv(time = rep(1,dim(events)[1]), event = events$IS_OBSERVED) ~ 
                        individual.activity 
                      + dyadic.shared.activity 
                      + closure
                      + strata(TIME)
                      , data = events)
print(summary(model.best))

# compute linear predictor (logarithm of relative event rate) implied by the model
logrisk <- predict(model.best, type = "lp")

# attach to events table
events$log.rel.rate <- logrisk
```
Then define a function to plot the histograms of the statistics (or predicted rate) to PDF files and call this function for all 14 events.
``` R
# function to plot histograms of given statistics over all instances associated with the given event.id
# note: these plots are saved in PDF files in the current working directory
create.hist <- function(event.id, statistics = c("individual.activity", "dyadic.shared.activity", "closure", "log.rel.rate")){
  sub.events <- events[events$EVENT_INTERVAL == event.id,]
  obs.event <- sub.events[sub.events$IS_OBSERVED == 1, ]
  for(statistic in statistics){
    values <- sub.events[,statistic]
    pdf(file = paste(sep = "", "hist_", statistic, "_event_", (event.id-1), ".pdf"),
        width = 7, height = 2.8)
    hist(values, 
         col = rgb(0.9, 0.9, 0.9), 
         main = paste(statistic, "of", "Event", (event.id-1), 
                      paste("(",obs.event[1,"TIME"],")", sep = "")), 
         xlab = statistic)  
    abline(v = obs.event[1,statistic], col = "red", lwd = 3)
    abline(v = mean(values), col = "black", lty = "dashed", lwd = 3)
    dev.off()
  }
}

# create the plots for all 14 events
ev.ids <- unique(events$EVENT_INTERVAL)
for(ev.id in ev.ids){
  create.hist(ev.id, c("individual.activity", "dyadic.shared.activity", "closure", "log.rel.rate"))
}
```
Note that the distributions for the first event show no variation at all. Indeed, at the time of the first event there is no history of previous events so that all sets of actors are equally likely to constitute the participant list of the first event.
The plots show, among others, that the model succeeds fairly well in explaining most of the events. Indeed the predicted event rate of most observed events is far in the top of the distribution over all associated alternative participant lists. However, two events (Event 4 and Event 12) have a predicted rate that is below the average over all alternatives. Thus, these two events are outliers that are not well explained by the model. An inspection of the respective network visualizations show that these two events are atypical since they involve many participants from both of the emerging dense groups.

The use of eventnet for directed RHEM (for instance, applied to email communication, citation networks, or virus spreading) is illustrated in the [tutorial for directed multicast interaction networks](https://github.com/juergenlerner/eventnet/wiki/Directed-RHEM-for-multicast-interaction-(tutorial)), where we also explain how to specify hyperedge statistics dependent on actor-level attributes.

## Exercises

We mention some exercises at the end of this tutorial to provide inspiration, or hints, for users interested in applying eventnet in different but related studies.

### Miss vs. Mrs

The first exercise is structured around the methodological question how we can test for (or control for) homophily with respect to exogenous actor-level covariates in RHEM. Seemingly, the DGG data does not come with such covariates: apparently, all of the 18 actors are female and we don't know their age or other demographic variables. However, looking at the [full actor names](https://raw.githubusercontent.com/juergenlerner/eventnet/master/data/dgg/dgg_actor_names.txt), repeated below, we see that there are two honorifics in use: [_Miss_ and _Mrs._](https://en.wikipedia.org/wiki/Miss) 
```
Mrs. Evelyn Jefferson
Miss Laura Mandeville
Miss Theresa Anderson
Miss Brenda Rogers
Miss Charlotte McDowd
Miss Frances Anderson
Miss Eleanor Nye
Miss Pearl Oglethorpe
Miss Ruth DeSand
Miss Verne Sanderson
Miss Myra Liddell
Miss Katherine Rogers
Mrs. Sylvia Avondale
Mrs. Nora Fayette
Mrs. Helen Lloyd
Mrs. Dorothy Murchison
Mrs. Olivia Carleton
Mrs. Flora Price
```
We might speculate that these honorifics are a proxy for age and/or family status and that, possibly, those with the same honorifics are more likely to co-attend the same events. What might give further support to this speculation is that the list above gives actor names in the order chosen by Davis, Gardner, and Gardner _to highlight the clustering into two groups_. We see that actors with the same honorific are mostly consecutive, with Mrs. Evelyn Jefferson being an exception.

We therefore formulate, for illustrative purposes, the following two research questions.
* RQ1: is there homophily with respect to the honorific (Miss vs. Mrs.) in the DGG data?
* RQ2: do the other network effects found above (a tendency for repeated co-attendance and the negative closure effect) still hold if we control for this homophily?

Empirically answering these questions is the objective of this exercise.

We give the following **hints**.

First, we have to provide the additional information (who is Miss and who is Mrs.) in the input data [DGG.csv](https://raw.githubusercontent.com/juergenlerner/eventnet/master/data/dgg/DGG.csv). To do so, we have to provide additional dummy events, giving the information who is "Mrs." For instance, we might define additional dummy events of type `is_mrs`, similar to the dummy events of type `add_actor`; this will add seven additional lines to the input file. 

Second, we need to extend the [configuration file](https://raw.githubusercontent.com/juergenlerner/eventnet/master/data/dgg/dgg.config.txt) by adding the new event type and by creating a new binary node-level attribute `is.mrs` that stores this actor covariate (similar to the attribute `at.risk`).

The configuration has to be further extended by adding a statistic capturing homophily. A possibility is to use a statistic of the following type:
```
  <statistic name="mrs_miss.difference" type="UNDIR_HYPEREDGE_PARTICIPANT_COVAR_DIFF_STATISTIC" node.attr.name.1="is.mrs" na.value="-1.0"/>
```
This statistic counts the number of pairs of participants that have a different value in the `is.mrs` attribute and divides by the total number of pairs among the event participants. It is a measure of heterogeneity, so that a negative parameter would provide support for homophily.
Since homophily might be found spuriously if one of the two classes attends events at a higher frequency, we suggest to control for another statistic giving the ratio of "Mrs" among the event participants:
```
  <statistic name="ratio.mrs" type="UNDIR_HYPEREDGE_PARTICIPANT_COVAR_AVG_STATISTIC" node.attr.name.1="is.mrs" na.value="-1.0"/>
```

Finally, the R code has to be extended to specify and fit models with the new statistics.

## Next tutorial

Recall that the use of eventnet for directed RHEM (for instance, applied to email communication, citation networks, or virus spreading) is illustrated in the [tutorial for directed multicast interaction networks](https://github.com/juergenlerner/eventnet/wiki/Directed-RHEM-for-multicast-interaction-(tutorial)), where we also explain how to specify hyperedge statistics dependent on actor-level attributes.
