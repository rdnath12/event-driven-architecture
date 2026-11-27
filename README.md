## generate cluster id
./kafka-storage.sh random-uuid

## create controller, broker nodes 
./kafka-storage.sh format -t lAO0k7QfR62bSdzMN0E2lA -c ../config/controller1.properties 
./kafka-storage.sh format -t lAO0k7QfR62bSdzMN0E2lA -c ../config/controller2.properties
./kafka-storage.sh format -t lAO0k7QfR62bSdzMN0E2lA -c ../config/broker1.properties
./kafka-storage.sh format -t lAO0k7QfR62bSdzMN0E2lA -c ../config/broker2.properties 

## start controller, broker 
./kafka-server-start.sh ../config/controller1.properties
./kafka-server-start.sh ../config/controller2.properties

./kafka-server-start.sh ../config/broker1.properties
./kafka-server-start.sh ../config/broker2.properties


## Check the cluster status
./kafka-metadata-quorum.sh --bootstrap-controller localhost:9093 describe --status 

## create topic with default partition , replication factor in active controller
./kafka-topics.sh --bootstrap-server localhost:9092 --create --topic order-event-topic

## check topic status
./kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic order-event-topic

## test producer
./kafka-console-producer.sh --bootstrap-server localhost:9092 --topic order-event-topic

## test consumer
./kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic order-event-topic --from-beginning

## check data
./kafka-dump-log.sh --deep-iteration --print-data-log \
--files /PATH/broker1-logs/order-events-3/0000000000000000.log

## describe consumer group
./kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group order-consumer-group

## Confluent Schema Registry - Avro
wget https://packages.confluent.io/archive/8.4/confluent-community-8.4.0.tar.gz

## Run Schema Registry
confluent-8.4.0/bin/schema-registry-start confluent-8.4.0/etc/schema-registry/schema-registry.properties 

## Verify schema registry
curl http://localhost:8085/subjects