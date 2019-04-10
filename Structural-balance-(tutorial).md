# Analyzing strucural balance in networks of signed events

In this tutorial we illustrate the analysis of networks of positive (friendly, cooperative) and negative (hostile, conflictive) interaction events with eventnet. Specifically, we describe how to test predictions of balance theory, such as "_the enemy of an enemy is a friend_" or "_the enemy of a friend is an enemy_."

Adding to previous, more basic tutorials, we illustrate two main issues: (1) how to assess the effect of exogenously given covariates (that is, externally defined properties of nodes or dyads) on dyadic interaction and (2) the different possibilities to model interaction events that are typed and/or weighted. 

## Background literature

Relational event models for typed and weighted events are described in the reference
* Lerner, Bussmann, Snijders, and Brandes (2013). **[Modeling frequency and type of interaction in event networks](http://cjssp.uni-corvinus.hu/index.php/cjssp/article/view/60)**. _Corvinus journal of sociology and social policy_, 4(1), 3-32.

The difference between models for the rate of typed events and models for the conditional event type is discussed in
* Lerner (2016). **[Structural balance in signed networks: Separating the probability to interact from the tendency to fight](https://doi.org/10.1016/j.socnet.2015.12.002)**. _Social Networks_, 45, 66-77. ([PDF of accepted manuscript](https://www.inf.uni-konstanz.de/exalgo/publications/l-sbsn-16.pdf))

## Data
In this tutorial we exemplarily analyze daily interaction events among state actors (sovereign countries) related with the Persian Gulf region from 1979 to 1999. Interaction events are typed by [WEIS codes](https://www.icpsr.umich.edu/icpsrweb/ICPSR/studies/5211) and have associated weights ranging from -10 to +10, where a negative weight indicates hostile/conflictive interaction and a positive weight indicates friendly/cooperative interaction. The interaction events have been extracted from news reports by the [Computational Event Data System](http://eventdata.parusanalytics.com/). Additionally, the file contains exogenous covariates (among others encoding geographic proximity of countries, trade, alliances, and capability scores) provided by the [Correlates of War project](http://www.correlatesofwar.org/); some of these exogenous covariates change by the year. The data is provided in the file [gulf_events.zip](https://github.com/juergenlerner/eventnet/raw/master/data/ir/gulf_events.zip) (file size 18MB; uncompressed file size 200MB), having the following structure:

```
"fine.grained.type";"Time";"Source";"Target";"Description";"Weight";"Type"
...
181;790415;"SYR";"LEB";"NONMIL DEMO ";-5.2;"conflict"
31;790416;"UAR";"ISR";"MEET        ";1;"cooperation"
32;790416;"USA";"ITA";"VISIT       ";1.9;"cooperation"
42;790416;"USA";"SAU";"ENDORSE     ";3.6;"cooperation"
...
```
The first event in this list encodes an event in which state `SYR` (Syria) initiated on 15th April 1979 (`790415`) an event of type `NONMIL DEMO` (non-military demonstration), having the WEIS code `181`, directed at state `LEB` (Lebanon). The event has negative weight (`-5.2`) and is therefore a negative, conflictive event (the distinction between conflictive and cooperative events is further given in the last column). The other three events in this list are events with varying levels of cooperativeness.  

The file further contains rows that are not interaction events among state actors, but that set covariates, as illustrated in the following list
```
"fine.grained.type";"Time";"Source";"Target";"Description";"Weight";"Type"
...
set.logCapRat;790101;"FRN";"GER";"log capability ratio";0.3124244;"set.logCapRat"
set.allies;790101;"FRN";"GER";"allies";1.0;"set.allies"
set.polityWeakLink;790101;"FRN";"GER";"polity score of less democratic actor";8.0;"set.polityWeakLink"
set.majPow;790101;"FRN";"GER";"dyad contains a major power";1.0;"set.majPow"
set.logTrade;790101;"FRN";"GER";"log1p of mutual trade";10.546209482901759;"set.logTrade"
set.contig;790101;"FRN";"GER";"states are contiguous";1.0;"set.contig"
setlogDist;790101;"FRN";"GER";"log1p of distance";5.521460917862246;"set.logDist"
set.logJointIGO;790101;"FRN";"GER";"log1p of number of joint IGOs";4.454347296253507;"set.logJointIGO"
set.logCapRat;790101;"FRN";"KEN";"log capability ratio";2.996605;"set.logCapRat"
set.allies;790101;"FRN";"KEN";"allies";0.0;"set.allies"
...
```
The first eight rows in this list set the various dyadic covariates on the dyad `(FRN,GER)`, France and Germany, for the year 1979. Values can change by the year and the respective rows have a timestamp of the form `yy0101` (1st January in the respective year) and appear before the first interaction event in that year. All covariates are symmetric, that is, values for the dyad `(GER,FRN)` are identical with `(FRN,GER)` and are not given explicitly. The last two rows in this list set covariates on the dyad connecting France with Kenya. As a side-note, this way to encode covariates is not space-efficient as some dyadic covariates could be computed from node-level covariates and some rarely change their values (which are nonetheless given explicitly each year). We have choosen this encoding to treat all covariates in a unified way - and since the data size is still manageable. We will describe below different ways how effects of these covariates on event rates and types can be tested.