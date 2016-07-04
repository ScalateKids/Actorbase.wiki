# Actorbase

## General structure

As previously stated, Actorbase is an application conceived to be used in a distributed fashion, balancing load
between multiple nodes as shown below:

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/ClusterP.png)


For every incoming connection a dedicated actor, named clientactor, is spawned; it is responsible for all incoming requests from the client that is connected, and his main role is to forward these requests directly to the mainG actorsG equally distributed across the nodes of a clusterG using cluster-sharding extension of Akka library. In this way, with mainG actorsG breeding their own hierarchy of subordinates, all incoming data is spread across the cluster network.

## Installation 

### Minimum requirements

In addition to JVM version 8, for a pleasing experience Actorbase requires at minimum:

* RAM: 1 GB;
* Disk space: 512MB;
* CPU: x64 - 1.2GHz;

### Installation steps

The system is basically constituted of two JAR (Java Archive) shipped with all dependencies libraries, there are just a few steps to follow to have the system running and ready to receive commands:

* run actorbase.jar in a shell;
* run actorbasecli.jar in a second shell.

That’s really all for a basic usage, and the procedure is the same for _Windows 10, Ubuntu 14.04 LTS, OSX - El
Capitan_ and following versions, though it’s possible to give Actorbase a custom configuration by running:

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Actorbase-BuildBin.png)