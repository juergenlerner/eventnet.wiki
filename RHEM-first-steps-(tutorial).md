Relational hyperevent models **(RHEM)** can be analyzed with eventnet.hyper which is an extension of eventnet to events involving any number of actors or nodes, such as meetings, co-authoring, multi-cast communication (e.g., email), or citation networks. While relational event models (REM) are for events involving exactly two nodes (for instance, one person making a phone call to another person), RHEM can model events that involve a varying and unrestricted number of nodes. Examples of such relational hyperevents include the following.
* Meetings among any number of participants;
* scientific papers written by any number of authors (co-author networks) or, more generally, teams of any size tackling given tasks or projects;
* persons sending emails to any number of recipients or, more generally, any form of multicast communication
* scientific papers citing any number of other papers; similarly: patents citing other patents
* infected persons transmitting a virus to any number of other persons
* any number of countries signing an agreement.

Note that the examples given above include undirected hyperevents (meetings, co-authoring, team work) and directed hyperevents (multicast communication, citation networks, transmission networks) in which there is a distinction between senders (sources of the event) and receivers (targets of the event). This tutorial illustrates the use of eventnet.hyper to analyze a network of meeting events with undirected RHEM. It assumes basic knowledge about eventnet for dyadic events; see for instance [this tutorial](https://github.com/juergenlerner/eventnet/wiki/First-steps-(tutorial)).

## References

RHEM for meeting events from contact diaries are proposed in
* Lerner, Lomi, Mowbray, Rollings, and Tranmer (2021). [**Dynamic network analysis of contact diaries.**](https://doi.org/10.1016/j.socnet.2021.04.001) _Social Networks_, 66:224-236. ([DOI: 10.1016/j.socnet.2021.04.001](https://doi.org/10.1016/j.socnet.2021.04.001))

A more general view of RHEM, including undirected and directed hyperevents, is given in the non peer-reviewed paper
* Lerner, Tranmer, Mowbray, and Hancean (2019). [**REM beyond dyads: relational hyperevent models for multi-actor interaction networks**](https://arxiv.org/abs/1912.07403). arXiv preprint [arXiv:1912.07403](https://arxiv.org/abs/1912.07403).

An application of directed RHEM to the analysis of virus transmission networks is published in
* Hâncean, Lerner, Perc, Ghita, Bunaciu, Stoica, and Mihaila (2021). [**The role of age in the spreading of COVID-19 across a social network in Bucharest**](https://doi.org/10.1093/comnet/cnab026). _Journal of Complex Networks_, 9(4). [https://doi.org/10.1093/comnet/cnab026](https://doi.org/10.1093/comnet/cnab026)

## Getting started

To follow the steps in this tutorial, download the latest version (i.e., the file with the highest version number) of `eventnet.hyper-x.y.jar` from the [list of JAR files](https://github.com/juergenlerner/eventnet/tree/master/jars). (Note that the files `eventnet.hyper-x.y-src.jar` contain source files which are only relevant if you want to see or modify the java code; to apply eventnet.hyper you need the executable JAR file, without "src" in its filename.) Moreover, the **replication data** ("Southern Women Data" from Davis, Gardner, and Gardner, 1941) is in the file "DGG.csv" [linked from here](https://github.com/juergenlerner/eventnet/tree/master/data/dgg) and the configuration for eventnet.hyper is in "dgg.config.txt" linked from the same page.

In contrast to eventnet for dyadic relational events, **not** all parts of a RHEM configuration for eventnet.hyper can be edited from the graphical user interface (GUI) but instead have to be edited directly in the configuration file (e.g., `dgg.config.txt` used in this tutorial). More precisely, the content of the tabs "files", "events", and "time" can be edited in the GUI (or directly in the file), but the three other tabs "attributes", "statistics", and "observations" have to be edited directly in the file (not in the GUI). Typically, one would start from an example configuration (e.g., `dgg.config.txt` used in this tutorial) and then copy, paste, and modify accordingly (see explanations given in this tutorial below). The configuration file can be edited with any text editor and also with common word processing software (e.g., MS word, open/libre office writer). Note however that the modified configuration file has to be saved as a plain text file (.txt) rather than in file types for formatted documents (such as .doc, .docx, .odt). An eventnet configuration is written in a custom XML format - but the actual file ending does not matter (.txt, rather than .xml, has been chosen in this tutorial since this will be more convenient for some operating systems or editors). 

Once a RHEM configuration has been prepared, it can be executed from within the GUI of eventnet.hyper or from a command line. For processing from the GUI, open eventnet.hyper by double-clicking on the JAR file; choose `file --> merge into current configuration`; select and open the configuration file; possibly check the options in the first three tabs; and click the `process` button. For executing a configuration in a file `dgg.config.txt` from a command line type, e.g., `java -jar eventnet.hyper-0.2.jar dgg.config.txt` or `java -Xmx16g -jar eventnet.hyper-0.2.jar dgg.config.txt` to execute with increased memory, etc. You can execute the example configuration in `dgg.config.txt` without any changes to that file, if the data file `DGG.csv` is in the same directory from which the JAR file is executed (if it is not, see the explanation below).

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
The first event (labeled with the string `1` in the column `event_index_chronologic`) takes place on February 23, 1936 (`1936/2/23`) and has the four participants Nora, Helen, Olivia, and Flora, given in four different rows of the table. From the second event (taking place on February 25), the snippet above lists two participants, Evelyn and Laura (the second event has more participants, see the full file, which are not given in this example for brevity). Thus, in general, an undirected hyperevent with _k_ participants is given in _k_ different rows of the table, listing its participants one by one. The table needs to provide a column indicating which rows belong to the same event and when does a new event start. In the example above, this "event interval id" is given by the column `event_index_chronologic`: consecutive rows with the same id belong to the same event; a new event starts whenever the id changes. Instead of `event_index_chronologic` we could also have used `event_index_dgg` (i.e., the event index chosen by Davis, Gardner, and Gardner, which is not chronologic), or - since event time is unique in the DGG data - we could also have used the `time` column to indicate which rows belong to the same event. This latter option would not work in hyperevent data in which several different events have the same time stamp, in which case one would need to provide the event id in a different column (as in the example given above).ha

Besides the rows in the input file that list the participants of the actual events, the example data file `DGG.csv` contains further rows that define the set of actors that could potentially be event participants. A RHEM compares the actual list of participants with sets of actors that could potentially have constituted the participant list of an event (but did not). To construct these "non events", eventnet.hyper needs the information who could potentially participate in an event at which point in time. This can be done for instance as in the following snippet from `DGG.csv`.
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

Eventnet configurations specify what the software should do with the input data. Configurations for RHEM, processed with eventnet.hyper, are in the first three parts ("files", "events", and "time") almost identical with the configurations for eventnet for dyadic events. The only crucial distinction is that in the "events" part, configurations for hyperevents necessarily have to map the event component `EVENT_INTERVAL_ID` to a column in the input file. As explained above, this values in this component specify which rows "belong" to the same event and when does a new event start. The three remaining parts of the configuration ("attributes", "statistics", and "observations") are very different for RHEM than for dyadic events. All parts of the configuration are explained in more detail in the following, giving emphasis on aspects that are different for hyperevents. We assume familiarity with eventnet configurations for dyadic events (see for instance the [first-steps tutorial](First-steps-(tutorial)) or [basic tutorial](Basic-tutorial)).

## RHEM configurations (files, events, and time)

The first part specifies one or several input **files** and their formatting. The snippet from `dgg.config.txt` below specifies the location of the single input file `DGG.csv` in the current directory and declares that the output of eventnet should also be written to the current directory.
``` XML
...
  <input.files accept=".csv" has.header="true" delimiter="COMMA" quote.char="DOUBLEQUOTE">
    <input.directory name="."/>
    <file name="DGG.csv"/>
  </input.files>
  <output.directory name="."/>
...
```
The values of the input/output directory, file name(s), cell delimiters, or quote characters can be updated if needed. 

The structure of the **events** is specified as in the following snippet.
``` XML
...
  <event.components>
    <component name="SOURCE" column.name="participant"/>
    <component name="TARGET" column.name="participant"/>
    <component name="TIME" column.name="time"/>
    <component name="TYPE" column.name="event_type"/>
    <component name="EVENT_INTERVAL_ID" column.name="event_index_chronologic"/>
  </event.components>
  <network.mode is.multimode="false"/>
  <event.types>
    <type name="event" implied="false" admits.loops="true"/>
    <type name="add_actor" implied="false" admits.loops="true"/>
  </event.types>
...
```
As indicated above, the only aspect of this part of the configuration that is different for hyperevents, than for dyadic events, is that the component `EVENT_INTERVAL_ID` has to be mapped to the column specifying which rows belong to the same event (in our example it is the column `event_index_chronologic` - but `time` would do as well since in this example, event times are unique). The event participants (the identifiers of the nodes that are part of the event's hyperedge) are given in the column `participant` to which we map the components `SOURCE` and `TARGET`. It may seem counterintuitive that undirected hyperevents should have sources or targets (actually they don't; all participants of one hyperevent are treated equally). This somewhat unfortunate naming just appears because the same software can also be used for directed hyperevents (or directed dyadic events) in which there is a distinction between sources and targets. So, for specifying undirected hyperevents just map the `SOURCE` and `TARGET` to the same column. The setting `<network.mode is.multimode="false"/>` declares that we analyze a one-mode network. (Actually, only directed hyperevents can be multi-mode where sources and targets are from different sets.) As explained above in our file we have two event types (`event` and `add_actor`), both of which have to admit loops (since sources and targets are identical). Another event component that is in frequent use (but not used in this example) is `WEIGHT`. As for dyadic events, an event weight is a numeric value associated with a given event. An example of an event weight for meeting events would be "duration"; for co-authoring events (i.e., published papers) the number of citations of the paper would be another example for the weight component.

Finally, the settings regarding **time** are specified in the following XML element.
``` XML
  <time time.format.type="DATE_TIME" interval.type="TIME" time.unit="1" calendar.time.unit="DAY" date.format.pattern="yyyy/MM/dd"/>
```
The element declares that time is given in date strings following the pattern `yyyy/MM/dd` (four digits for the year, followed by a slash, followed by up to two digits for the month, followed by a slash, followed by up to two digits for the day). See [https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html) for an exhaustive explanation of date format patterns. The value of the field `interval.type` declares which events are considered as simultaneous. In this case events with the same event time (i.e., events that happen on the same day) are considered simultaneous. Note, however, that in this example data there are no different events happening on the same day, so that `interval.type="EVENT_INTERVAL"` would specify the identical model.