# Analyzing strucural balance in networks of signed events

In this tutorial we illustrate the analysis of networks of positive (friendly, cooperative) and negative (hostile, conflictive) interaction events with eventnet. Specifically, we describe how to test predictions of balance theory, such as "_the enemy of an enemy is a friend_" or "_the enemy of a friend is an enemy_."

Adding to previous, more basic tutorials, we illustrate two main issues: (1) how to assess the effect of exogenously given covariates (that is, externally defined properties of nodes or dyads) on dyadic interaction and (2) the different possibilities to model interaction events that are typed and/or weighted. 

## Background literature

Relational event models for typed and weighted events are described in the reference
* Lerner, Bussmann, Snijders, and Brandes (2013). **Modeling frequency and type of interaction in event networks**. _Corvinus journal of sociology and social policy_, 4(1), 3-32.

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