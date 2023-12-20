# Apache Kafka is an open-source distributed event streaming platform.

## Key topics :

1. Kafka Cluster - set of kafka servers or brokers (min 3 in prod).
2. Kafka Broker - Act as an agent between Producer and Consumer.
3. Kafka Topic - Identifying mechanism to request which data from a broker
4. Kafka partitions - Topics can be partitioned. To achieve high capacity topics will partitioned and distributed with different machines.
5. Offset - Messages are ordered in the partition. Each message has incremental id, which denotes the position in the partition. offset will be assigned at the time of arrival.
6. Zookeeper - is a service in a kafka cluster, which manages the state of all brokers.
