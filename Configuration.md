## Configuration

### Configuration sample 

Being an akka based application, it is possible to customize and tweak all aspects of the actor model engine by providing a custom application.conf, as explained at reference.conf.
In addition to the standard configuration provided for akka applications, there are some attributes specific of Actorbase:

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Actorbase-Config.png)

The _–config=path/to/config.cfg_ is optional.

As shown in the image, there is a part of the configuration dedicated to the distribution of the load between multiple nodes in a cluster, Actobase is in fact a scale-out oriented system, and it is possible to set all cluster configurations offered by Akka library.

### Default configuration sample

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Default-Config.png)

### Security

Actorbase supports also crypto communications.

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Default-Config2.png)

### Building from sources

Actorbase was conceived and developed using SBT (Simple Building Tool) as building and dependencies man- ager tool making the compilation and building from sources extremely easy to achieve just by adding a build.sbt file inside a Maven-like folder tree:

![](https://github.com/ScalateKids/Actorbase-Documents/blob/master/img/RQ/DevManual/Actorbase-FromSourceSbt.png)

As shown in the image, there are some external libraries needed to build the system:

* **Spray**: (_http://spray.io/_) An open source toolkit for building REST/HTTP-based integration layers on top of Scala and Akka; mainly used for the server component in order to expose communication API and to Marshall database contents.