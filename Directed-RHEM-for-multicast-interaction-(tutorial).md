This tutorial illustrates how to specify and estimate relational hyperevent models (RHEM) for directed multicast interaction networks, such as email communication, citation networks, or virus transmission networks. In general, a directed hyperevent has a set of source nodes and a set of target nodes. (This marks a difference to undirected hyperevents that have a single set of participants without any distinction of source and target.) In many empirical applications - though not necessarily - directed hyperevents have a single source node and a set of target nodes of any size. For instance, an email message has a single sender (the source of the hyperevent) and any number of receivers (the set of targets of the hyperevent). This tutorial illustrates directed RHEM mostly for the single-source, multiple-target case. We assume familiarity with basic RHEM (see, for instance, the [RHEM first steps tutorial](https://github.com/juergenlerner/eventnet/wiki/RHEM-first-steps-(tutorial))) and indirectly with the use of eventnet in general (see, for instance, the [first-steps tutorial](First-steps-(tutorial)) or [basic tutorial](Basic-tutorial)).

A general reference for RHEM is Lerner, Lomi, Mowbray, Rollings, and Tranmer (2021). [**Dynamic network analysis of contact diaries.**](https://doi.org/10.1016/j.socnet.2021.04.001) _Social Networks_, 66:224-236. ([DOI: 10.1016/j.socnet.2021.04.001](https://doi.org/10.1016/j.socnet.2021.04.001)), which defines and applies undirected RHEM. 

RHEM for directed hyperevents, as discussed in this tutorial, are treated in: Lerner and Lomi (2023). [**Relational hyperevent models for polyadic interaction networks**](https://doi.org/10.1093/jrsssa/qnac012). _Journal of the Royal Statistical Society: Series A_  [https://doi.org/10.1093/jrsssa/qnac012](https://doi.org/10.1093/jrsssa/qnac012).

RHEM (undirected and directed) have first been defined in the preprint (not peer-reviewed): Lerner, Tranmer, Mowbray, and Hancean (2019). [**REM beyond dyads: relational hyperevent models for multi-actor interaction networks**](https://arxiv.org/abs/1912.07403). arXiv preprint [arXiv:1912.07403](https://arxiv.org/abs/1912.07403). 

## Replication data

As illustrating data we use the _Enron email data_, which is a collection of email messages among employees of Enron Corporation that has been published after the company filed for bankruptcy. More precisely we use that part of the data, compiled by [Zhou et al. (2007)](#references), which has also been used by [Perry and Wolfe (2013)](#references). The replication data along with further pointers to its sources is available at [https://github.com/juergenlerner/eventnet/tree/master/data/enron](https://github.com/juergenlerner/eventnet/tree/master/data/enron). 

The input data for eventnet is in the single CSV file [`enron_events.csv`](https://github.com/juergenlerner/eventnet/raw/master/data/enron/enron_events.csv). The data comprises 21,635 email messages among 156 employees, along with the actor-level attributes _gender_, _senior_, and _department_. An illustrating configuration for the analysis described in this tutorial is in the file [`enron_config.txt`](https://github.com/juergenlerner/eventnet/raw/master/data/enron/enron_config.txt), which can be processed with the eventnet extension for hyperevents, available in the JAR files `eventnet.hyper-x.y.jar`, see the [wiki](https://github.com/juergenlerner/eventnet/wiki) for further information. To process this configuration with eventnet call, for instance, the command
```
java -Xmx8g -jar eventnet.hyper-0.3.jar enron_config.txt
```
This requires that the data file `enron_events.csv` is in the same directory from which you execute the command (otherwise update the input directory in the configuration file). While the example configuration [`enron_config.txt`](https://github.com/juergenlerner/eventnet/raw/master/data/enron/enron_config.txt) is sufficient for the analysis described below, some variations are illustrated in the larger configuration file [`enron_config_large.txt`](https://github.com/juergenlerner/eventnet/raw/master/data/enron/enron_config_large.txt).

In the following we describe how to specify the configuration from scratch via the eventnet GUI (which is possible since eventnet version 1.0). Recall that there is a [troubleshooting help page](https://github.com/juergenlerner/eventnet/wiki/Troubleshooting-(help)), which lists some common problems and tries to come up with solutions.

## Structure of the input data for directed RHEM

The format to specify directed hyperevents is similar to that for undirected hyperevents; see [here](https://github.com/juergenlerner/eventnet/wiki/RHEM-first-steps-(tutorial)#structure-of-the-input-data-for-rhem) for the respective explanation. The difference is that directed hyperevents have sources and targets. Since events can have varying numbers of sources and/or targets, a single event has to be coded in several rows in the input table, one for each source/target. For instance, consider the following excerpt from the file `enron_events.csv`
``` CSV
"message.id","sender.id","receiver.id","time","type","weight"
...
16,138,58,914298240,"email",1
16,138,26,914298240,"email",1
16,138,45,914298240,"email",1
16,138,53,914298240,"email",1
17,45,138,914997420,"email",1
17,45,113,914997420,"email",1
17,45,53,914997420,"email",1
18,138,53,915416460,"email",1
19,138,59,915423060,"email",1
...
```
From that data snippet we see that email message number `16` has been sent by employee `138` to the four receivers `58`, `26`, `45`, and `53`. This is followed by email message number `17`, sent by `45` to the three receivers `138`, `113`, and `53`. The next email in the list has the message id `18` and has been sent by `138` to the single receiver `53`; followed by email number `19` sent by `138` to the single receiver `59`. Thus, for representing a hyperevent with one source and _k_ target nodes, we need _k_ different rows in the table. An "event id" (in our example given in the column `message.id`) clarifies which rows belong together to form one single hyperevent.

The fourth column in the table gives the event time (the numbers represent seconds - but the time granularity is nevertheless given by the minute). This is followed by the column `type` which does not vary for the email events (the type of email events is always equal to `email`; however, the `type` column is used to distinguish email events from dummy events used to set actor attributes, as explained below) and by the the column `weight` (the weight does not vary for emails in our data; however, the `weight` column is used to set the values of some actor-level covariates).

Besides the rows of the input data table that define the actual events, we create a number of "dummy events" to define the set of actors (who could potentially send or receive emails) and to define various actor-level attributes. Since in our data neither the set of actors, nor their attributes, change over time, all dummy events are listed before the first email event and have as time stamp a value smaller than all the time stamps of the emails (for instance, the minimum time minus one). 

The `add.actor` events to define the set of actors have the same structure as for undirected RHEM, see [here](https://github.com/juergenlerner/eventnet/wiki/RHEM-first-steps-(tutorial)#structure-of-the-input-data-for-rhem). To provide an example, consider the following snippet from the file `enron_email.csv`.
```
"message.id","sender.id","receiver.id","time","type","weight"
...
0,154,154,910930019,"add.actor",1
0,155,155,910930019,"add.actor",1
0,156,156,910930019,"add.actor",1
1,138,59,910930020,"email",1
2,138,15,911459940,"email",1
...
```
In that example, we see three `add.actor` events, adding the actors number `154`, `155`, and `156`. (Note that, in general, node ids can be arbitrary text, not necessarily numbers.) The respective actors are given as the source and the target of the dummy event. The event id given in the first column of all dummy events has been set to `0` (this id won't be used; any value different from that of the email events will do) and the time of the dummy events is smaller than that of all the email events. The three dummy events are followed by two email events, each of which has a single receiver.

Besides the `add.actor` events we list several dummy events that set the values of actor-level attributes. These attribute-setting dummy events have a similar structure as the `add.actor` events. In our data we define four binary attributes by the following types of dummy events: `is.female`, `is.senior`, `is.in.Trading`, and `is.in.Legal` (the latter two define whether the respective employee works in the trading department, or in the legal department, respectively). In general, we only have to specify those actors that have a non-zero value in a given attribute - zero is implied by not specifying any value. Moreover, we (redundantly) code the department in which the employee works by dummy events of type `department` taking integer values: `2` for the trading department, `1` for the legal department, and `0` for employees working in any other department. The values in the `weight` column always have to be numbers (integers or decimal). However, the `department` attribute will be understood as a categorical variable: we just use the information whether two employees work in the same or in a different department. The following snippet from `enron_events.csv` illustrates some of the attribute-setting dummy events.
``` CSV
"message.id","sender.id","receiver.id","time","type","weight"
...
0,149,149,910930019,"is.senior",1
0,153,153,910930019,"is.senior",1
0,154,154,910930019,"is.senior",1
0,155,155,910930019,"is.senior",1
0,156,156,910930019,"is.senior",1
0,1,1,910930019,"department",2
0,2,2,910930019,"department",2
0,3,3,910930019,"department",2
0,4,4,910930019,"department",1
...
```
We see that actors number `149`, `153`, `154`, `155`, and `156` are senior employees (it is implied that `150`, `151`, and `152` are junior employees), that employees `1`, `2`, and `3` work in the trading department (department coded by the value `2`), and that employee `4` works in the legal department (coded by the value `1`).

The R code file [`enron_preprocess.R`](https://github.com/juergenlerner/eventnet/blob/master/data/enron/enron_preprocess.R) illustrates how to create the input file for RHEM (`enron_events.csv`) from differently structured data.

## Differences to configurations for undirected RHEM

In the first part of a configuration for directed RHEM there are few differences to configurations for undirected RHEM, discussed in the [RHEM first steps tutorial](https://github.com/juergenlerner/eventnet/wiki/RHEM-first-steps-(tutorial)). One notable difference is that for directed RHEM the event components `SOURCE` and `TARGET`, specified in the **events tab**, map to different columns in the input CSV file since there is a distinction between the sources of events and the targets of events. (Recall that when specifying configurations for undirected RHEM, the components `SOURCE` and `TARGET` typically map to the same column giving the participant of the undirected hyperevent.) Other major differences are that attributes, statistics, and observations for directed hyperevents are different from their counterparts for undirected hyperevents. In fact, there are many more possibilities for directed hyperevents.

In the following we provide details on the configuration for the Enron email data, serving as an example for directed RHEM.

## RHEM configurations (files, events, and time)

The parts in the configuration giving the location and format of the input file(s) and the output directory can be set as usual for [dyadic REM](https://github.com/juergenlerner/eventnet/wiki/Basic-tutorial) or for [undirected RHEM](https://github.com/juergenlerner/eventnet/wiki/RHEM-first-steps-(tutorial)). 

In the **events tab**, we map the event component `SOURCE` to the column `sender.id` (giving the id of the employee that sends the message) and we map `TARGET` to the column `receiver.id` in which the ids of the receivers are listed. The `EVENT_INTERVAL_ID` is mapped to the column giving the message ids, which serve to identify which rows in the input file belong together to define one hyperevent (see the discussion on the input format given above). The event components `TIME`, `TYPE`, and `WEIGHT` map to the columns of the respective name in lower case. See the screenshot below.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/enron_tutorial_events_tab_upper.png" width="600px" alt="events tab" />

The email communication network is a one-mode network (senders and receivers belong to the same set of nodes), which also means that node set names do not have to be specified. 

Clicking on the **learn event types from file** button fills the first column of the table in the lower part of the **events tab**. Source node sets and target node sets do not have to be specified (since it is a one-mode network). In the last column (**allow loops**) we check the box of all event types except `email` (see the screenshot below). Indeed, events of type `email` indicate which sender sends a message to which receivers and in the enron data a sender never sends an email to herself. All other event types are dummy events, setting the values of node-level attributes, where the id of the node whose values are to be set are given in the `SOURCE` and `TARGET` fields, implying that the event types have to admit loops.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/enron_tutorial_events_tab_lower.png" width="600px" alt="events tab" />

In the Enron email data, **time** is given as integers (representing seconds). However, since time resolution is by the minute, we define a **time unit** to be 60 (seconds). The **event interval type** is set to `EVENT_INTERVAL`, which implies that each hyperevent is assumed to happen on its own - even if another hyperevent has the same time stamp. (This happens in only a few cases in the enron data so that simultaneous events can be ignored.) See a screenshot of the **time tab** below.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/enron_tutorial_time_tab.png" width="600px" alt="time tab" />

## RHEM configurations (attributes)

In the configuration for the Enron email data, there are different types of attributes. First there is a series of five node-level attributes recording the given actor attributes (see above): `is.female`, `is.senior`, `is.in.Trading`, `is.in.Legal`, and `department`. Attributes can be specified in the **attributes tab** in the eventnet GUI. The screenshots below demonstrate how to define the node-level attribute `is.female`. 

Click on the button **create attribute**. In the next dialog, set **attribute class** to `NODE_LEVEL` and the **type name** to `DEFAULT_NODE_LEVEL_ATTRIBUTE`; click on **ok**. In the next dialog enter the **name** `is.female` and choose `SET_VALUE_TO` as the *update type*. The latter setting declares that values encountered in the CSV file overwrite previous values of the same attribute (if any) and do not increment previous values (contrast this to the settings for the attributes recording past `email` events, explained below). At the bottom of this dialog, under **updates by events**, click on the button **add event type** and in the next dialog that opens select `is.female` for the **event type** and click on the button **set**. The event type `is.female` then appears in the former dialog and clicking on the **ok** button creates the attribute.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/enron_tutorial_attribute_tab_female_upper.png" width="450px" alt="attribute tab" />

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/enron_tutorial_attribute_tab_female_event_response.png" width="350px" alt="attribute tab" />

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/enron_tutorial_attribute_tab_female_lower.png" width="450px" alt="attribute tab" />

Creating the other node-level attributes proceeds in a similar way. The difference is that these attributes respond to other event types. To create these events more efficiently you can click on the **edit copy** button in the **attributes tab** (and change the settings accordingly), or you could open the current configuration file in a text editor and copy, paste, and adapt the settings of the node level attributes, as shown in the snipped below. (Then read the modified configuration into the eventnet GUI via `file --> merge into current configuration`.)

``` XML
  <attribute name="is.female" class="NODE_LEVEL" type="DEFAULT_NODE_LEVEL_ATTRIBUTE" description="">
    <attr.update type="SET_VALUE_TO"/>
    <event.response event.type="is.female" direction="OUT"/>
  </attribute>
  <attribute name="is.senior" class="NODE_LEVEL" type="DEFAULT_NODE_LEVEL_ATTRIBUTE" description="">
    <attr.update type="SET_VALUE_TO"/>
    <event.response event.type="is.senior" direction="OUT"/>
  </attribute>
  <attribute name="is.in.trading" class="NODE_LEVEL" type="DEFAULT_NODE_LEVEL_ATTRIBUTE" description="">
    <attr.update type="SET_VALUE_TO"/>
    <event.response event.type="is.in.Trading" direction="OUT"/>
  </attribute>
  <attribute name="is.in.legal" class="NODE_LEVEL" type="DEFAULT_NODE_LEVEL_ATTRIBUTE" description="">
    <attr.update type="SET_VALUE_TO"/>
    <event.response event.type="is.in.Legal" direction="OUT"/>
  </attribute>
  <attribute name="department" class="NODE_LEVEL" type="DEFAULT_NODE_LEVEL_ATTRIBUTE" description="">
    <attr.update type="SET_VALUE_TO"/>
    <event.response event.type="department" direction="OUT"/>
  </attribute>
```

Then we have one node-level attribute `at.risk` giving the information which actors can send or receive. (This attribute is not really needed in for this data since the set of actors does not change over time. But in general, this attribute demonstrates the mechanism how varying actor sets could be specified.) The snippet from the configuration file below shows the settings of the `at.risk` attributes. The specification via the GUI works similarly to the other node-level attributes.

``` XML
  <attribute name="at.risk" class="NODE_LEVEL" type="DEFAULT_NODE_LEVEL_ATTRIBUTE" description="">
    <attr.update type="SET_VALUE_TO"/>
    <event.response event.type="add.actor" direction="OUT"/>
  </attribute>
```
Finally, there are three attributes storing information on past events in different ways. The directed hyperedge attribute `emails` records for each directed hyperedge all past events on that hyperedge. For instance, for a hyperedge `h=(A,{B,C,D})` the value of the attribute `emails` on `h` at a given time `t` is a function of all emails sent by `A` to the receiver set `{B,C,D}` before `t`. Note that the receiver set has to be exactly the set `{B,C,D}`; if an email has been sent by `A` to, say, `{B,C,D,E}`, then this past email has no influence on the value on the hyperedge `h`. We let the influence of past events decay over time with a half life period of one week (note that 10,080 minutes are one week). See [this tutorial](https://github.com/juergenlerner/eventnet/wiki/Structural-balance-(tutorial)) for general information on specifying decay in eventnet.

To specify the directed hyperedge attribute `emails` via the eventnet GUI, click on the **create attribute** button in the **attributes tab**; then select the attribute class `DIR_HYPER_LEVEL` and the type name `DEFAULT_DHE_ATTRIBUTE`; click on **ok**. In the _create attribute dialog_, give the name `emails`, select the update type `INCREMENT_VALUES_BY` (meaning that update values are added to the current attribute values, rather than set as the new attribute values), check the box right before **decays**, and give a **halflife** of `10080.0` time units. See the screenshot below.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/enron_tutorial_attribute_tab_emails_upper.png" width="500px" alt="attribute tab" />

Further down in the dialog, click on the **add event type** button and in the dialog that opens, select the **event type** `email` and click on the **set** button. In the former dialog click on **ok** to create the attribute. The corresponding snipped in the configuration file looks like this:

``` XML
  <attribute name="emails" class="DIR_HYPER_LEVEL" type="DEFAULT_DHE_ATTRIBUTE" description="">
    <attr.update type="INCREMENT_VALUE_BY" decay.time.scale="TIME_UNIT" halflife="10080.0"/>
    <event.response event.type="email"/>
  </attribute>
```
Strictly speaking, the attribute `emails` captures all information about past events that is needed to define hyperedge statistics (i.e., explanatory variables in RHEM). However, for defining some statistics (see below) we specify two more attributes, `èmails.dyadic` and `emails.undirected`, that redundantly store information about past email events in different ways. Specifically, `emails.dyadic` is a dyad-level attribute, dependent on past events. For instance, a past email sent by actor `A` to the receiver set `{B,C,D}` updates the values of the attribute `emails.dyadic` on three dyads: `(A,B)`, `(A,C)`, and `(A,D)`. This attribute is later used to compute the various triadic closure statistics (see below). To create the attribute `emails.dyadic` via the GUI, click on **create attribute** and in the next dialog, choose the class `DYAD_LEVEL` and the type name `DYAD_LEVEL_ATTRIBUTE_FROM_DHE`; click on **ok** and in the following dialogs type the name `emails.dyadic` and otherwise choose the identical settings as for the directed hyperedge attribute `emails`.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/enron_tutorial_attribute_tab_emails_dyadic_class.png" width="500px" alt="attribute tab" />

Finally, the attribute `emails.undirected` stores information of past email events on undirected hyperedges. For instance, a past email sent by actor `A` to the receiver set `{B,C,D}` updates the value of the attribute `emails.undirected` on the undirected hyperedge `{A,B,C,D}` (disregarding who is the sender of the email). This attribute is later used to compute the statistic `undirected.repetition`, which recognizes patterns of repeated communication within a fixed group with turn-taking among the senders. This pattern arises for instance from the reply-to-all functionality typically offered by email clients: a receiver of a past message replies to the sender and to all other receivers. Creating the attribute `emails.undirected` is nearly identical to the creation of `emails` or `emails.dyadic`, taking into account that the attribute class is `UNDIR_HYPER_LEVEL` and the type name is `DEFAULT_UHE_ATTRIBUTE`. 

Exhaustive information about all classes and types of attributes relevant for specifying RHEM is given in the [reference guide on RHEM effects](https://github.com/juergenlerner/eventnet/wiki/RHEM-effects-(reference-guide)); see the section **event network attributes**.

## RHEM configurations (statistics)

We compute a series of hyperedge statistics which later serve as the explanatory variables in RHEM. We have statistics of different types: statistics dependent on the size of the receiver set, statistics that are functions of the actor-level attributes _gender_, _seniority_, and _department_, and statistics dependent on past events, capturing "network effects". Among the latter there are again several different types representing different structural patterns in email communication.

Exhaustive information about all classes and types of statistics relevant for specifying RHEM is given in the [reference guide on RHEM effects](https://github.com/juergenlerner/eventnet/wiki/RHEM-effects-(reference-guide)); see the section **RHEM statistics**.

### Statistics: hyperedge size
The statistic `num.receivers` gives the size of the target set of the directed hyperedge, that is, the number of receivers. To specify this statistic in the eventnet GUI, go the the **statistics tab** and click on the **create statistic** button. Then, in the dialog that opens, select the class `DHE`, type name `DHE_SIZE_STAT`, give the name (`num.receivers`), check the box **endpoint** and select `TARGET`. (A respective statistic counting the number of source nodes is not needed for the email data since each email has exactly one sender, so that the source size does not vary.) Click on **ok** to create the statistic.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/enron_tutorial_statistics_num_receivers.png" width="500px" alt="statistics tab" />

### Statistics: actor-level attributes
For each of the two actor-level attributes `is.female` and `is.senior`, we define a series of four hyperedge statistics: giving the covariate value of the sender, the average over the receivers, the average absolute difference between the sender and the receivers, and the average absolute difference among all pairs of receivers. Below we illustrate the definition of these statistics for the attribute `is.senior`; the respective definitions for the `is.female` attribute are done by changing the node attribute name.

To create the attribute `sender.seniority`, click on the **create attribute** button. Then select the class `DHE`, type name `DHE_NODE_STAT`, give the name of the statistic, select the node attribute `is.senior`, endpoint `SOURCE`, and missing value `-1.0` (or any negative number). At the bottom of the dialog, check the box below **set function to aggregate values** and choose `AVERAGE`. Click on **ok** to create the attribute.
 
<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/enron_tutorial_statistics_sender_seniority_upper.png" width="500px" alt="statistics tab" />

To create the attribute `receiver.avg.seniority` proceed very similarly. The only difference is to select `TARGET` as the endpoint. The most efficient way is to click on the **edit copy** button right of `sender.seniority`, adapt the name, and make the single change; then click on **ok**. To define `receiver.pair.abs.diff.seniority`, set endpoint equal to `TARGET` and set the function to aggregate values to `ABSDIFF`. Finally, for `sender.receiver.abs.diff.seniority`, **uncheck the box before endpoint** and set the function to aggregate values to `ABSDIFF`. The snippet from the configuration file defining these four attributes looks like this.

``` XML
  <statistic name="sender.seniority" type="DHE_NODE_STAT" node.attr.name.1="is.senior" na.value="-1.0" endpoint="SOURCE">
    <aggregation.function type="AVERAGE"/>
  </statistic>
  <statistic name="receiver.avg.seniority" type="DHE_NODE_STAT" node.attr.name.1="is.senior" na.value="-1.0" endpoint="TARGET">
    <aggregation.function type="AVERAGE"/>
  </statistic>
  <statistic name="receiver.pair.abs.diff.seniority" type="DHE_NODE_STAT" node.attr.name.1="is.senior" na.value="-1.0" endpoint="TARGET">
    <aggregation.function type="ABSDIFF"/>
  </statistic>
  <statistic name="sender.receiver.abs.diff.seniority" type="DHE_NODE_STAT" node.attr.name.1="is.senior" na.value="-1.0">
    <aggregation.function type="ABSDIFF"/>
  </statistic>
```
The effect of the statistic `sender.seniority` can reveal whether senior employees are more or less likely to send emails, while `receiver.avg.seniority` measures whether senior employees are more or less likely to receive emails. The effect of the statistic `sender.receiver.abs.diff.seniority` can reveal whether employees have a tendency to send emails to other employees of the same or different seniority. Note that the statistic captures the difference in seniority; that is, a **negative**  parameter would reveal **homophily** with respect to seniority. Finally, the statistic `receiver.pair.abs.diff.seniority` can assess whether employees have a tendency to send emails to homogeneous receiver sets (mostly composed of senior employees or mostly composed of junior employees), regardless of the sender's own seniority. Again, receiver-set homophily would be revealed by a negative parameter.

The respective attributes related with the node attribute `is.female` are done accordingly, changing `is.senior` to `is.female`. It might be most efficient to do this in the configuration file, doing copy, past, search, and replace with a text editor; then the modified configuration file has to be merged into the current configuration in the eventnet GUI.

The parameter `na.value` in the definitions above has no importance in our empirical example since none of the actor-level attributes has any missing value (so we just set `na.value` to an arbitrary value that does not appear in our data). However, given data with missing values (represented by `-1` in the example above), the statistics would compute averages only over nodes (senders or receivers) with non-missing values. 

The two statistics giving the attribute value of the sender and the average value over the receivers are also specified for the two binary attributes `is.in.legal` and `is.in.trading` (see the example configuration). However, the respective homophily statistics (measuring differences between sender and receiver, or among the receivers) are defined on the categorical attribute `department`. Recall that `department` takes integer values: `2` for the trading department, `1` for the legal department, and `0` for employees working in any other department (see above). However, these values are not interpreted numerically but as categorical values that just reveal whether employees work in the same or in different departments. This is specified by setting `CATDIFF` (instead of `ABSDIFF`) for the function to aggregate values. These statistics computes the fraction of sender-receiver pairs such that the sender works in a different department than the receiver, respectively the fraction of receiver pairs working in different departments. Again, negative parameter values would point to homophily with respect to the employees' department.

### Statistics for network effects: exact repetition

The tendency to repeat email communication with exactly the same sender and the same set of receivers is captured by the statistic `repetition`, defined below. The tendency to repeat email communication within a fixed group of actors, but with turn-taking among the senders, is captured by the statistic `undirected.repetition`. To illustrate the difference, if an email from actor `A` to receivers `{B,C,D}` is eventually repeated by another email from the same sender (`A`) to the same set of receivers (`{B,C,D}`), then this pattern is captured by `repetition`. In contrast, if an email from actor `A` to receivers `{B,C,D}` is eventually followed by another email from the sender `B` to the set of receivers `{A,C,D}`, then this pattern is captured by `undirected.repetition`. In the second example, a receiver of the first email (`B`) sends a message to the previous sender (`A`) and to all other receivers (`C` and `D`). This pattern is frequent in email communication due to the reply-to-all functionality.

To specify the `repetition` statistic via the eventnet GUI, click on **create attribute**, select the class `DHE` and the type name `DHE_REPETITION_STAT`, type the name of the statistic, select direction equal to `OUT`, **do _not_ check the box "endpoint"**, and select the hyperedge attribute `emails`; then click on **ok**. Settings for `undirected.repetition` are similar. The only difference (apart from the name of the statistic) are the direction which is set equal to `SYM` and the hyperedge attribute `emails.undirected`. See the screenshots below.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/enron_tutorial_statistics_repetition.png" width="400px" alt="statistics tab" />
<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/enron_tutorial_statistics_undirected_repetition.png" width="400px" alt="statistics tab" />

### Statistics for network effects: partial receiver set repetition

Besides exact repetition, multicast communication often gives rise to interaction events that partially, but not exactly, repeat receiver lists. Such patterns can point to a clustering in the set of actors. This effect is related with subset repetition in [undirected RHEM](https://github.com/juergenlerner/eventnet/wiki/RHEM-first-steps-(tutorial)): sets of actors that jointly participate in the same event are often more likely to co-participate in future events - possibly together with varying other participants. In the case of directed single-source, multiple-receiver events, we have two versions of subset repetition: partial receiver set repetition that is independent of the sender and sender-specific partial receiver set repetition.

We note that the statistics type `DHE_SUB_REPETITION_STAT` is much more versatile and can also be used to define (subset) reciprocation, generalized reciprocation, interaction among receivers, and more (discussed further below in this tutorial). See the [reference guide on RHEM effects](https://github.com/juergenlerner/eventnet/wiki/RHEM-effects-(reference-guide)) for an exhaustive treatment.

In the example configuration for the Enron email data we define a list of statistics capturing receiver subset repetition of varying order. The argument `source.size=0` implies that this form of subset repetition is independent of the sender. For instance, if an email sent by actor `A` to receiver set `{B,C,D}` is eventually followed by an email sent by actor `E` to receiver set `{B,C,F,G}`, then this could point to receiver subset repetition of order one and two (note that the two actors `B` and `C` jointly receive both messages). The argument `target.size` may range from 1 up to the maximal number of receivers of any email in the data. However it is usually the case that for high values of the target size the statistic is too sparse in the Enron email data to be included in a model. Models in general can be specified by a subset of the statistics computed by eventnet.

The screenshot below illustrates how to define partial receiver set repetition of order one. Among others, direction is set to `OUT`, **endpoint is unchecked**, the source size is set to `0`, and the target size is set to `1`. Further down in the dialog the function to aggregate values can be set to `AVERAGE`; however, this is not necessary since this setting is the default. To define partial receiver set repetition of higher order, increase the values of the target size.

<img src="https://github.com/juergenlerner/eventnet/blob/master/img/wiki/enron_tutorial_statistics_sub_repetition.png" width="500px" alt="statistics tab" />

The statistics for sender-specific partial receiver set repetition are rather similar. The only difference is that we set the argument `source.size` to one, requiring that the sender of events is repeated together with subsets of receivers of varying size. For instance, if an email sent by actor `A` to receiver set `{B,C,D}` is eventually followed by an email by the same sender (`A`) to receiver set `{B,C,F,G}`, then this could point to sender-specific receiver subset repetition of order one and two (note that the two actors `B` and `C` jointly receive both messages and both messages have been sent by `A`). If the second message has been sent by another actor `E`, instead of `A`, the two emails would not point to sender-specific receiver set repetition. Below we list the first four of these statistics that are included in the example configuration. Note that here the argument `target.size` ranges from zero to ten. Indeed sender-specific partial receiver set repetition of order zero captures a "sender outdegree" effect: the more emails have been sent by an actor `A` (towards any receiver set) the higher the rate of future events sent by the same actor `A` towards any, potentially different, receiver set.
``` XML
  <statistic name="s.r.sub.rep.0" type="DIR_HYPEREDGE_SUB_REPETITION_STATISTIC_AVG" hyperedge.attr.name.1="emails" source.size="1" target.size="0"/>
  <statistic name="s.r.sub.rep.1" type="DIR_HYPEREDGE_SUB_REPETITION_STATISTIC_AVG" hyperedge.attr.name.1="emails" source.size="1" target.size="1"/>
  <statistic name="s.r.sub.rep.2" type="DIR_HYPEREDGE_SUB_REPETITION_STATISTIC_AVG" hyperedge.attr.name.1="emails" source.size="1" target.size="2"/>
  <statistic name="s.r.sub.rep.3" type="DIR_HYPEREDGE_SUB_REPETITION_STATISTIC_AVG" hyperedge.attr.name.1="emails" source.size="1" target.size="3"/>
   ...
```

### Statistics for network effects: (generalized) reciprocation
To include reciprocation and generalized reciprocation in RHEM for multicast interaction networks we add the three statistics defined below. The statistic `reciprocation` captures patterns in which a receiver of a previous email sends an email to the sender of that same previous email. For instance, if an email send by actor `A` to receivers `{B,C}` is eventually followed by an email from `B` to `{A,D,E}`, then this could point to reciprocation. Note that `B`, a receiver of the previous emails sends a message among others to the previous sender `A`.
``` XML
  <statistic name="reciprocation" type="DIR_HYPEREDGE_SUB_RECIPROCATION_STATISTIC_AVG" hyperedge.attr.name.1="emails" source.size="1" target.size="1"/>
  <statistic name="sender.indeg" type="DIR_HYPEREDGE_SUB_RECIPROCATION_STATISTIC_AVG" hyperedge.attr.name.1="emails" source.size="1" target.size="0"/>
  <statistic name="receiver.outdeg" type="DIR_HYPEREDGE_SUB_RECIPROCATION_STATISTIC_AVG" hyperedge.attr.name.1="emails" source.size="0" target.size="1"/>
```
Generalized reciprocation is included by the two statistics measuring the indegree of the sender and the outdegree of the receiver. The statistic `sender.indeg` is a function of previous emails received by the sender of the current hyperedge. For instance, if an email sent by actor `A` to receivers `{B,C}` is eventually followed by an email from `B` to `{D,E,F}`, then this could point to an effect of the sender's indegree: actor `B` receives a message and then becomes the sender of another message which, however, is not directed to the original sender but to other actors in the network. The statistic `receiver.outdeg` is a function of previous emails sent by the receiver of the current hyperedge. For instance, if an email sent by actor `A` to receivers `{B,C}` is eventually followed by an email from actor `D` to `{A,E,F}`, then this could point to an effect of the receiver's outdegree: actor `A` sends a message and then receives another message which, however, does not originate from a receiver of the first message but from another actor (`D`) in the network. 

Since in our example data, the source size is constrained to be equal to one (single-sender events), neither the `source.size` nor the `target.size` argument of the subset reciprocation statistics can be set to any value larger than one (note that such a statistic would be necessarily zero).

### Statistics for network effects: addressing senders and their receivers
Yet another structural pattern in directed hyperevent networks arises if events are sent to the sender of a previous event, jointly with some of the receivers of the same previous event. For instance, the pattern arises in citation networks if a paper cites another paper and some of the references of the latter. This effect can be included by a statistic measuring two what extent does the target set of the current hyperedge contain sources and targets of the same previous event. These statistics, dubbed "interaction among receivers" in the following, are similar to subset repetition in the receiver set. The difference is that interaction among receivers additionally requires that senders of previous events are also included among the targets. For instance, if an email sent by actor `A` to the receiver set `{B,C,D}` is eventually followed by an email sent by actor `E` to receivers `{A,B,C,F}`, then this could point to an effect of interaction among receivers of order one and two. Note that the sender of a past event (`A`) receives another event jointly with two of the receivers of the same past event (`B` and `C`). In the example configuration we include interaction among receivers up to order ten. Below we give the definition for order one, two, and three. Note that the argument `source.size` cannot be larger than one since every event has just a single sender. If the argument `source.size` in the definition below was zero, then the statistic would be identical with partial receiver set repetition.
``` XML
  <statistic name="interact.receivers.1" type="DIR_HYPEREDGE_TARGET_CONTAINS_SRC_TRG_STATISTIC_AVG" hyperedge.attr.name.1="emails" source.size="1" target.size="1"/>
  <statistic name="interact.receivers.2" type="DIR_HYPEREDGE_TARGET_CONTAINS_SRC_TRG_STATISTIC_AVG" hyperedge.attr.name.1="emails" source.size="1" target.size="2"/>
  <statistic name="interact.receivers.3" type="DIR_HYPEREDGE_TARGET_CONTAINS_SRC_TRG_STATISTIC_AVG" hyperedge.attr.name.1="emails" source.size="1" target.size="3"/>
```

### Statistics for network effects: triadic closure

Finally, we add a list of statistics capturing four variants of triadic closure in directed hyperevent networks: transitive closure, cyclic closure, shared sender, and shared receiver. The definition of these statistics is nearly identical. The only difference is in the arguments `direction.1` and `direction.2`. For instance, if we have two past events on the hyperedges `(A,{B,C})` and `(C,{D,E,F})`, then the two-path from `A` over `C` to `D` would be transitively closed by a future event on the hyperedge `h=(A,{D,G})`. In the definition of `transitive.closure` we set `direction.1=OUT` (meaning that past events "out" of the source `A` of `h` are considered) and we set `direction.2=IN` (meaning that past events "into" the targets `D` and `G` of `h` are considered). 
``` XML
  <statistic name="transitive.closure" type="DIR_HYPEREDGE_CLOSURE_STATISTIC" dyad.attr.name.1="emails.dyadic" direction.1="OUT"
             dyad.attr.name.2="emails.dyadic" direction.2="IN">
    <function.combine.parallel type="SUM"/>
    <function.combine.serial type="MIN"/>
  </statistic>
  <statistic name="cyclic.closure" type="DIR_HYPEREDGE_CLOSURE_STATISTIC" dyad.attr.name.1="emails.dyadic" direction.1="IN"
             dyad.attr.name.2="emails.dyadic" direction.2="OUT">
    <function.combine.parallel type="SUM"/>
    <function.combine.serial type="MIN"/>
  </statistic>
  <statistic name="shared.sender" type="DIR_HYPEREDGE_CLOSURE_STATISTIC" dyad.attr.name.1="emails.dyadic" direction.1="IN"
             dyad.attr.name.2="emails.dyadic" direction.2="IN">
    <function.combine.parallel type="SUM"/>
    <function.combine.serial type="MIN"/>
  </statistic>
  <statistic name="shared.receiver" type="DIR_HYPEREDGE_CLOSURE_STATISTIC" dyad.attr.name.1="emails.dyadic" direction.1="OUT"
             dyad.attr.name.2="emails.dyadic" direction.2="OUT">
    <function.combine.parallel type="SUM"/>
    <function.combine.serial type="MIN"/>
  </statistic>
```
## Observation generators for directed hyperevents
Finally we define two observation generators for directed hyperevents. Both specify conditional-size RHEM, that is, an observed hyperevent is only compared with non-event hyperedges that have the same number of receivers. Both observations apply case-control sampling where we sample 100 non-event hyperedges associated with each observed event. The difference between the two observations is that the second (`EMAILS_COND_SENDER`) conditions on the sender of events, while the first (`EMAILS`) considers also varying senders. For example, in the conditional-sender observation, an observed email event `(A,{B,C,D})` is compared only with non-event hyperedges of the form `(A,{E,F,G})`. That is, the sender of all associated non-event hyperedges matches the sender `A` of the observed event. Thus, the second observation conditions on the observation that `A` is the sender of the next email and models the probability of the different possible receiver sets. In the first observation (not conditioning on the sender, an observed email event `(A,{B,C,D})` is also compared with non-event hyperedges of the form `(H,{E,F,G})`. That is, the sender of the alternatives can be different from the sender of the observed event. 
``` XML
  <observation name="EMAILS" type="CONDITIONAL_SIZE_DIR_HYPEREDGE_OBSERVATION" exclude.loops="true" apply.case.control.sampling="true"
 number.of.non.events="100" non.events.are.per.observed.event="true" source.is.non.zero.on.attr="at.risk" target.is.non.zero.on.attr="at.risk">
    <consider.event.type name="email"/>
  </observation>
  <observation name="EMAILS_COND_SENDER" type="CONDITIONAL_SIZE_DIR_HYPEREDGE_OBSERVATION" exclude.loops="true" apply.case.control.sampling="true"
 number.of.non.events="100" non.events.are.per.observed.event="true" target.is.non.zero.on.attr="at.risk" condition.on.source="true">
    <consider.event.type name="email"/>
  </observation>
```
This configuration can be executed from within the eventnet GUI or from a command line; see for instance the [tutorial for undirected RHEM](https://github.com/juergenlerner/eventnet/wiki/RHEM-first-steps-(tutorial)). Executing the configuration will produce two output files, one for each observation. In these output files are all statistics for the observed events and the sampled non-event hyperedges. These tables serve as input for subsequent estimation of RHEM parameters.

Recall that there is a [troubleshooting help page](https://github.com/juergenlerner/eventnet/wiki/Troubleshooting-(help)), which lists some common problems and tries to come up with solutions.

## Fitting RHEM in R 

Once the statistics of all observed events and sampled non-events have been computed, estimating parameters of directed RHEM is nearly identical with estimation of undirected RHEM; see the [tutorial for undirected RHEM](https://github.com/juergenlerner/eventnet/wiki/RHEM-first-steps-(tutorial)). 

The given example configuration computes two tables containing statistics of events and sampled non-events: `enron_events_EMAILS_COND_SENDER.csv` for RHEM conditioning on the sender of observed events and `enron_events_EMAILS.csv` for models with unconstrained sender. We first demonstrate how to fit the conditional-sender models.

Import of the **survival** package, import of statistics tables, scaling and normalization can be done by the following code.
``` R
library(survival)

## set the working directory
setwd("<output directory of eventnet>")

## read the output table of eventnet (observation that conditions on the sender of events)
events.cond.sender <- read.csv("enron_events_EMAILS_COND_SENDER.csv")

# scale and standardize statistics of network effects, but not those dependent on actor-level attributes
# (network effects are consecutive at the end of the list of variables, starting with "repetition")
first.network.var <- which(names(events.cond.sender) == "repetition")
events.cond.sender[,c(first.network.var:ncol(events.cond.sender))] <- 
  log1p(events.cond.sender[,c(first.network.var:ncol(events.cond.sender))])
events.cond.sender[,c(first.network.var:ncol(events.cond.sender))] <- 
  scale(events.cond.sender[,c(first.network.var:ncol(events.cond.sender))])
```
The RHEM parameters are estimated, and printed, by the following code.
``` R
RHEM.cond.sender <- coxph(Surv(time = rep(1,nrow(events.cond.sender)), event = events.cond.sender$IS_OBSERVED) ~ 
                receiver.avg.female + sender.receiver.abs.diff.gender + receiver.pair.abs.diff.gender
              + receiver.avg.seniority + sender.receiver.abs.diff.seniority + receiver.pair.abs.diff.seniority
              + receiver.avg.in.legal + receiver.avg.in.trading
              + sender.receiver.frac.diff.department + receiver.pair.frac.diff.department
              + repetition + undirected.repetition
              + r.sub.rep.1 + r.sub.rep.2 + r.sub.rep.3 + r.sub.rep.4
              + s.r.sub.rep.1 + s.r.sub.rep.2 + s.r.sub.rep.3
              + receiver.outdeg + reciprocation # receiver outdegree is generalized reciprocation
              + interact.receivers.1 + interact.receivers.2 + interact.receivers.3
              + shared.sender + shared.receiver + transitive.closure + cyclic.closure
              + strata(EVENT_INTERVAL) # tells the coxph() function which events and non-events belong together
              , data = events.cond.sender
)
summary(RHEM.cond.sender)
```
The `summary` function produces the following output.
``` R
  n= 2185135, number of events= 21635 
                                          coef exp(coef)  se(coef)       z Pr(>|z|)    
receiver.avg.female                   0.219641  1.245630  0.024258   9.054  < 2e-16 ***
sender.receiver.abs.diff.gender      -0.183692  0.832192  0.022855  -8.037 9.18e-16 ***
receiver.pair.abs.diff.gender        -0.253179  0.776329  0.065085  -3.890  0.00010 ***
receiver.avg.seniority                0.293897  1.341646  0.023726  12.387  < 2e-16 ***
sender.receiver.abs.diff.seniority   -0.424174  0.654310  0.022048 -19.239  < 2e-16 ***
receiver.pair.abs.diff.seniority     -0.794566  0.451777  0.067545 -11.763  < 2e-16 ***
receiver.avg.in.legal                 0.056552  1.058182  0.032392   1.746  0.08084 .  
receiver.avg.in.trading              -0.074086  0.928592  0.027771  -2.668  0.00764 ** 
sender.receiver.frac.diff.department -0.761449  0.466989  0.022743 -33.480  < 2e-16 ***
receiver.pair.frac.diff.department   -1.152018  0.315999  0.066083 -17.433  < 2e-16 ***
repetition                           -0.221134  0.801609  0.010503 -21.054  < 2e-16 ***
undirected.repetition                 0.391074  1.478567  0.012535  31.199  < 2e-16 ***
r.sub.rep.1                           0.089352  1.093465  0.017765   5.030 4.92e-07 ***
r.sub.rep.2                           0.110003  1.116282  0.009434  11.660  < 2e-16 ***
r.sub.rep.3                           0.139472  1.149666  0.020037   6.961 3.38e-12 ***
r.sub.rep.4                           0.251532  1.285994  0.053559   4.696 2.65e-06 ***
s.r.sub.rep.1                         0.673897  1.961867  0.012031  56.012  < 2e-16 ***
s.r.sub.rep.2                         0.515046  1.673716  0.024208  21.276  < 2e-16 ***
s.r.sub.rep.3                         1.224557  3.402658  0.165597   7.395 1.42e-13 ***
receiver.outdeg                       0.049117  1.050343  0.015838   3.101  0.00193 ** 
reciprocation                         0.062297  1.064278  0.008610   7.236 4.64e-13 ***
interact.receivers.1                  0.163721  1.177886  0.006907  23.705  < 2e-16 ***
interact.receivers.2                  0.289874  1.336259  0.037116   7.810 5.72e-15 ***
interact.receivers.3                  0.630084  1.877769  0.145110   4.342 1.41e-05 ***
shared.sender                         0.352236  1.422244  0.015731  22.391  < 2e-16 ***
shared.receiver                      -0.009318  0.990725  0.015840  -0.588  0.55635    
transitive.closure                   -0.024740  0.975563  0.018704  -1.323  0.18592    
cyclic.closure                       -0.120893  0.886129  0.013922  -8.684  < 2e-16 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```
For instance, we find that female employees and senior employees receive emails at a higher rate. We find homophily between the sender and receiver, and among receiver pairs, for the attributes `gender`, `seniority`, and `department`. 

Among the network effects we get a negative parameter for `repetition` and a positive parameter for `undirected.repetition`. These two effects have to be considered together. Both effects consider repeated interaction within a fixed set of actors. However, while repetition requires that the sender of repeated events has to be identical to the sender of past events, undirected repetition allows turn taking among the given set of actors. Together the findings on these two effects suggest that actors have a tendency to interact within given groups - but that the sender of the last event within that group is less likely to be the sender of the next event than another member of the group.

All effects on (sender-specific) partial repetition of receiver sets, interaction among receivers, and (generalized) reciprocation are consistently positive. Among the triadic effects, having received emails from a common third actor (`shared.sender` effect) increases interaction rates and there is a tendency against cyclic closure.

Estimation of the RHEM that does not condition on the sender of observed events can be done by very similar code. However, since in that RHEM the sender is also varying, we can include additional effects that are only functions of the sender. In the given example configuration, these are the effects `sender.female`, `sender.seniority`, `sender.in.legal`, `sender.in.trading`, `s.r.sub.rep.0` ("sender-specific partial receiver set repetition of order zero", that is, the outdegree of the sender), and `sender.indeg`.

## References

* Lerner, Lomi, Mowbray, Rollings, and Tranmer (2021). [**Dynamic network analysis of contact diaries.**](https://doi.org/10.1016/j.socnet.2021.04.001) _Social Networks_, 66:224-236. ([DOI: 10.1016/j.socnet.2021.04.001](https://doi.org/10.1016/j.socnet.2021.04.001))
* Lerner and Lomi (2021). [**Relational hyperevent models for polyadic interaction networks**](https://arxiv.org/abs/2112.10552). arXiv preprint [arXiv:2112.10552](https://arxiv.org/abs/2112.10552)
* Lerner, Tranmer, Mowbray, and Hancean (2019). [**REM beyond dyads: relational hyperevent models for multi-actor interaction networks**](https://arxiv.org/abs/1912.07403). arXiv preprint [arXiv:1912.07403](https://arxiv.org/abs/1912.07403).
* Zhou, Goldberg, Magdon-Ismail, & Wallace (2007). **Strategies for cleaning organizational emails with an application to enron email dataset**. In _5th Conf. of North American Association for Computational Social and Organizational Science_.
* Perry & Wolfe (2013). **Point process modelling for directed interaction networks**. _Journal of the Royal Statistical Society: Series B_, 75(5), 821-849.