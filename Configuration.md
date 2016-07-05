## Configuration

### Configuration sample 

Being an akka based application, it is possible to customize and tweak all aspects of the actor model engine by providing a custom application.conf, as explained at reference.conf.
In addition to the standard configuration provided for akka applications, there are some attributes specific of Actorbase:

```scala
// storekeeper actors configuration
storekeepers {
  role = ""                // Optional: set role for storekeepers
  max-instances = 100000   // max instance inside the cluster
  instances-per-node = 20  // max instance per node, define storekeepers per collection
  size = 256               // number of keys stored per storekeeper
  save-method = "snapshot" // save method, can be 'snapshot' or 'onchange'
  snapshot-conf {             // snapshot configuration, mandatory for 'snapshot' save-method
    first-snapshot-after = 20 // ignored with 'onchange' policy
    snapshot-every = 50       // sets how many seconds between every save
  }
}

// storage configuration
persistence {
  save-folder = "actorbasedata/"      // folder where all data will be saved
  encryption-algorithm = "AES"        // encryption algorithm
  encryption-key = "hsujHu6UshHJslkV" // AES encryption key
}

name = actorbase  // actorsystem name
name = ${?NAME}   // Optional: env variable for actorsystem name

listen-on = "127.0.0.1"   // address listening for connections
listen-on = ${?LISTEN_ON} // Optional: env variable for listen address

exposed-port = 9999             // port open to connections
exposed-port = ${?EXPOSED_PORT} // Optional: env variable for port

seed-host = "127.0.0.1"   // base seed-node
seed-host = ${?SEED_HOST} // Optional: env variable for base seed-node

seed-port = 2500          // base seed-port
seed-port = ${?SEED_PORT} // Optional: env variable for base seed-port

shard-number = 40               //shard number for cluster sharding, rule of thumb: number of nodes x 10
shard-number = ${?SHARD_NUMBER} //Optional: env variable for shard number

// akka.cluster.use-dispatcher = cluster-dispatcher // cluster dispatcher, can be used to tune akka based
                                                    // on the system running the application
// cluster-dispatcher {
//  type = "Dispatcher"
//  executor = "fork-join-executor"
//  fork-join-executor {
//    parallelism-min = 2
//    parallelism-factor = 1.0
//    parallelism-max = 4
//  }
//   throughput = 100
//}
```

The _–config=path/to/config.cfg_ is optional.

As shown in the image, there is a part of the configuration dedicated to the distribution of the load between multiple nodes in a cluster, Actobase is in fact a scale-out oriented system, and it is possible to set all cluster configurations offered by Akka library.

### Default configuration sample

```scala
akka {

  loggers = ["akka.event.slf4j.Slf4jLogger"]
  loglevel = "INFO"

  extensions = [
    "com.romix.akka.serialization.kryo.KryoSerializationExtension$",
    "akka.cluster.metrics.ClusterMetricsExtension",
    "akka.cluster.pubsub.DistributedPubSub"]

  actor {

    provider = "akka.cluster.ClusterActorRefProvider"

    default-mailbox {
      mailbox-type = "akka.dispatch.UnboundedControlAwareMailbox"
    }
 
    cluster {
      auto-down-unreachable-after = off
      roles = [master]
      roles = ${?ROLES}
      min-nr-of-members = 1
      seed-nodes = [
        "akka.tcp://"${name}"@"${seed-host}":2500"]

    sharding {
      remember-entities = on
    }

    failure-detector {
      threshold = 12.0
      acceptable-heartbeat-pause = 25s
      heartbeat-interval = 5s
      heartbeat-request {
        expected-response-after = 20s
      }
    }
  }

  remote {
    log-remote-lifecycle-events = off
    maximum-payload-bytes = 100000000 bytes
    maximum-payload-bytes = ${?MAXIMUM_PAYLOAD_BYTES}

    netty.tcp {
      log-remote-lifecycle-events = off
      hostname = "127.0.0.1"
      port = ${seed-port}

      message-frame-size =  100000000b
      # message-frame-size = ${?MAXIMUM_PAYLOAD_BYTES}b

      send-buffer-size =  100000000b
      # send-buffer-size = ${?MAXIMUM_PAYLOAD_BYTES}b

      receive-buffer-size =  100000000b
      # receive-buffer-size =  ${?MAXIMUM_PAYLOAD_BYTES}b

      maximum-frame-size = 100000000b
      # maximum-frame-size =  ${?MAXIMUM_PAYLOAD_BYTES}b
    }

    transport-failure-detector {
      heartbeat-interval = 30 s
      acceptable-heartbeat-pause = 12 s
    }
  }
}
```

For _roles_, _message-frame-size_, _send-buffer-size_, _receive-buffer-size_ and _maximum-payloads-bytes_ is possible to use environment variables just by setting them in the node where the server has been started. 

### Security

Actorbase supports also crypto communications.

```scala
spray {
  io {
    read-buffer-size="4kspspray.io.tcp.keep-alive=1"
  }
  can {
    server {
      ssl-encryption = off
    }
  }
}

ssl {
  certificate-file = "cert/actorbase.com.jks"
  certificate-password = "vhjMYi9NRV"
}

akka.cluster.metrics.enabled=off
akka.persistence.journal.plugin = "akka.persistence.journal.inmem"
akka.persistence.snapshot-store.plugin = "akka.persistence.snapshot-store.local"
akka.log-dead-letters=off
```

### Building from sources

Actorbase was conceived and developed using SBT (Simple Building Tool) as building and dependencies man- ager tool making the compilation and building from sources extremely easy to achieve just by adding a build.sbt file inside a Maven-like folder tree:

```scala
name := "actorbase"

version := "1.0"

scalaVersion := "2.11.8"

organization := "com.actorbase"

libraryDependencies ++= Seq(
  "com.typesafe.akka" %% "akka-actor" % "2.4.6",
  "com.typesafe.akka" %% "akka-testkit" % "2.4.6",
  "com.typesafe.akka" %% "akka-cluster-sharding" % "2.4.6",
  "com.typesafe.akka" %% "akka-cluster-tools" % "2.4.6",
  "com.typesafe.akka" % "akka-cluster-metrics_2.11" % "2.4.6",
  "com.typesafe.akka" %% "akka-slf4j" % "2.4.6",
  "com.typesafe" % "config" % "1.2.1",
  "org.scalatest" % "scalatest_2.11" % "2.2.6" % "test",
  "io.spray" %% "spray-can" % "1.3.3",
  "io.spray" %% "spray-routing" % "1.3.3",
  "io.spray" %% "spray-json" % "1.3.2",
  "org.mindrot" % "jbcrypt" % "0.3m",
  "com.github.t3hnar" % "scala-bcrypt_2.10" % "2.6",
  "com.github.romix.akka" %% "akka-kryo-serialization" % "0.4.1",
  "org.apache.maven.plugins" % "maven-shade-plugin" % "2.4.3",
  "ch.qos.logback" % "logback-classic" % "1.1.3"
)

javaOptions ++= Seq("-Xmx2048m")
```

As shown in the image, there are some external libraries needed to build the system:

* **Spray**: (http://spray.io/) An open source toolkit for building REST/HTTP-based integration layers on top of Scala and Akka; mainly used for the server component in order to expose communication API and to Marshall database contents.

* **scalaj-http**: (https://github.com/scalaj/scalaj-http) A fairly simple http library for Scala, used in the driver component in order to establish a communication with the REST API server;

* **json4s**: (http://json4s.org/) Used in the driver component to expose a pretty formatted JSON (JavaScript Object Notation) version of the data retrieved from the server

* **scala-bcrypt**: (https://github.com/t3hnar/scala-bcrypt) Scala version of the encryption library Bcrypt, used on the server side to store hashes of sensitive data;

* **Akka**: (http://akka.io/) A toolkit and runtime environment to build highly concurrent, distributed, and resilient message-driven applications on the JVM; it is the core of the system and it is used in the server-side component.