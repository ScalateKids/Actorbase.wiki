## Configuration

### Configuration sample 

Being an akka based application, it is possible to customize and tweak all aspects of the actor model engine by providing a custom application.conf, as explained at reference.conf.
In addition to the standard configuration provided for akka applications, there are some attributes specific of Actorbase:

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Actorbase-Config.png)

The _–config=path/to/config.cfg_ is optional.

As shown in the image, there is a part of the configuration dedicated to the distribution of the load between multiple nodes in a clusterG , Actobase is in fact a scale-outG oriented system, and it is possible to set all clusterG configurations offered by Akka library.