This tutorial illustrates how to specify and estimate relational hyperevent models (RHEM) for directed multicast interaction networks, such as email communication, citation networks, or virus transmission networks. In general, a directed hyperevent has a set of source nodes and a set of target nodes. (This marks a difference to undirected hyperevents that have a single set of participants without any distinction of source and target.) In many empirical applications - though not necessarily - directed hyperevents have a single source node and a set of target nodes of any size. For instance, an email message has a single sender (the source of the hyperevent) and any number of receivers (the set of targets of the hyperevent). This tutorial illustrates directed RHEM mostly for the single-source, multiple-target case. We assume familiarity with basic RHEM (see, for instance, the [RHEM first steps tutorial](https://github.com/juergenlerner/eventnet/wiki/RHEM-first-steps-(tutorial))) and indirectly with the use of eventnet in general (see, for instance, the [first-steps tutorial](First-steps-(tutorial)) or [basic tutorial](Basic-tutorial)).

As a reference for directed RHEM we point to Lerner, Tranmer, Mowbray, and Hancean (2019). [**REM beyond dyads: relational hyperevent models for multi-actor interaction networks**](https://arxiv.org/abs/1912.07403). arXiv preprint [arXiv:1912.07403](https://arxiv.org/abs/1912.07403). That preprint defines RHEM for undirected and directed hyperevents, although its empirical applications are only about the undirected case. A more elaborate paper on directed RHEM is in preparation.

## Replication data

As illustrating data we use the _Enron email data_, which is a collection of email messages among employees of Enron Corporation that has been published after the company filed for bankruptcy in 2001. More precisely we use that part of the data, cleaned and processed by [Zhou et al. (2007)](#further-references), which has also been used by [Perry and Wolfe (2013)](#further-references). The replication data along with further pointers to its sources is available at [https://github.com/juergenlerner/eventnet/tree/master/data/enron](https://github.com/juergenlerner/eventnet/tree/master/data/enron). 

The input data for eventnet is in the single CSV file [`enron_events.csv`](https://github.com/juergenlerner/eventnet/raw/master/data/enron/enron_events.csv). The data comprises 21,635 email messages among 156 employees, along with the actor-level attributes _gender_, _senior_, and _department_.

## Data format for directed RHEM

The format to specify directed hyperevents is similar to that for undirected hyperevents. Since events can have varying numbers of sources and/or targets, a single event has to be coded in several rows in the input table, one for each source/target. For instance, consider the following excerpt from the file `enron_events.csv`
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

## Further references

* Lerner, Tranmer, Mowbray, and Hancean (2019). [**REM beyond dyads: relational hyperevent models for multi-actor interaction networks**](https://arxiv.org/abs/1912.07403). arXiv preprint [arXiv:1912.07403](https://arxiv.org/abs/1912.07403).
* Zhou, Goldberg, Magdon-Ismail, & Wallace (2007). **Strategies for cleaning organizational emails with an application to enron email dataset**. In _5th Conf. of North American Association for Computational Social and Organizational Science_.
* Perry & Wolfe (2013). **Point process modelling for directed interaction networks**. _Journal of the Royal Statistical Society: Series B_, 75(5), 821-849.