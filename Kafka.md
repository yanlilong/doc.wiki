##  Kafka Definition
Kafka is to be used in the real-time streaming data architectures to provide real-time analytics.
Kafka has excellent performance, but is not good for Complex event process and   data aggregations
## Kafka usecases
### Messaging
als message broker to decouple processing from data producers and to buffer unprocessed messages or other usecases.
### Website Activity Tracking
### Metrics
### Log Aggregation
### Stream Processing
### Event Sourcing
### Commit Log

##  Kafka Architecture


# Usage of ZooKeeper in karfka
Kafka uses ZooKeeper  to store its metadata. For Example: location of partitions and the configuration of topics
Kafka has a  zookeeper single node Zookeeper instance
start the instance with the following script bin/zookeeper-server-start.sh:

the following properties is configured for zookeeper:

`the directory where the snapshot is stored.

dataDir=/tmp/zookeeper

the port at which the clients will connect

clientPort=2181

disable the per-ip limit on the number of connections since this is a non-production config

maxClientCnxns=0

Disable the adminserver by default to avoid port conflicts.
Set the port to something non-conflicting if choosing to enable this

admin.enableServer=false?????
admin.serverPort=8080`



`if [ $# -lt 1 ];
then    echo "USAGE: $0 [-daemon] zookeeper.properties"   exit 1    fi    base_dir=$(dirname $0)    if [ "x$KAFKA_LOG4J_OPTS" = "x" ]; then  export KAFKA_LOG4J_OPTS="-Dlog4j.configuration=file:$base_dir/../config/log4j.properties"  fi
if [ "x$KAFKA_HEAP_OPTS" = "x" ]; then   export KAFKA_HEAP_OPTS="-Xmx512M -Xms512M"  fi   EXTRA_ARGS=${EXTRA_ARGS-'-name zookeeper -loggc'}
COMMAND=$1    case $COMMAND in   -daemon)   EXTRA_ARGS="-daemon "$EXTRA_ARGS   shift   ;;  *)   ;;    esac    exec $base_dir/kafka-run-class.sh $EXTRA_ARGS org.apache.zookeeper.server.quorum.QuorumPeerMain "$@"`    

if the script hasn't parameters( less than 1), print USAGE: bin/zookeeper-server-start.sh [-daemon] zookeeper.properties

The variable $0 is the basename of the program as it was called, in this script, the basename is bin/zookeeper-server-start.sh
-daemon表示以后台进程运行

if KAFKA_LOG4J_OPTS 为空， 把kafka /config/log4j.properties 作为 log4j的配置文件

$@ is all of the parameters passed to the script. 

### Start Kafka


### KafkaProducer
KafkaProducker is a class of Kafka Producker API, That means, it is a client of kafka 
 This client allows applications to send streams of data to topics in the Kafka cluster. 
KafkaProducer uses the following config setting parameters:
1. Acks
The Kafka Producer configures acks to control record durability. The ”all” acks setting ensures full commit of record to all replicas and is most durable and least fast setting(slowly setting).
2.batch.size 
The producer config property batch.size defaults to 16K bytes
3.linger.ms
The producer config property linger.ms defaults to 0. You can set this so that the Producer will wait this long before sending if batch size not exceeded.
4.buffer.memory
 The buffer.memory controls total memory available to a producer for buffering. If records get sent faster than they can be transmitted to Kafka then and this buffer will get exceeded then additional send calls block up to max.block.ms after then Producer throws a TimeoutException

###Kafka Consumer
Implementation of a consumer:

1. set properties for consumer config
2. create KafkaConsumer object
3 subscribe to the topic
4.receive messages

### Difference between .close() and .flush()




## Kafka Spring example
### Topic config
 KafkaAdmin class can  can automatically add topics to the broker.
BOOTSTRAP_SERVERS_CONFIG the default config  "kafka-broker1:9092" (streaming server config)
 bootstrap.servers: A list of host/port pairs to use for establishing the initial connection to the Kafka cluster.
### Producer config
KafkaProducerist a client to create a producer to send records with strings containing sequential numbers as the key/value pairs. 
The producer consists of a pool of buffer space
### Publishing Messages
### Consumer config
### Consumer Messages

### Kafka Serializer
In kafka producer and consumer config, we must configure serializer and deserializer for topic.


### Kafka in spring-boot
in spring-boot we write a kafka consumer, this consumer subscribe an event from alfresco docrobot project.
And used a kafka listener to subscribe event.
How can start kafka listener?