# Kafka

Kafka KRaft cluster (3 controllers + 3 brokers) with Kafka UI.

**Version**: Apache Kafka 4.4.0 (KRaft mode) | Kafka UI 0.7.2

This learning cluster runs six Kafka nodes and a UI, so it is resource-intensive. Its brokers advertise `localhost`, which works for clients on the Docker host, not for clients on another computer. Broker data is not configured with named persistent volumes.

## Start

```bash
make up kafka
```

## Access

- **Brokers**: `localhost:29092`, `localhost:3081`, `localhost:3082`
- **Kafka UI**: http://localhost:3083

## Commands

```bash
# Create topic
docker exec kafka-broker-1 kafka-topics.sh --create --topic my-topic \
  --bootstrap-server localhost:9092 --partitions 3 --replication-factor 3

# List topics
docker exec kafka-broker-1 kafka-topics.sh --list --bootstrap-server localhost:9092

# Produce messages
docker exec -it kafka-broker-1 kafka-console-producer.sh \
  --broker-list localhost:9092 --topic my-topic

# Consume messages
docker exec -it kafka-broker-1 kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 --topic my-topic --from-beginning
```

## Raspberry Pi and Arduino

A Pi can read sensor values from an Arduino Uno over USB serial and publish them to Kafka. An Uno cannot run a Kafka broker; the classic Uno R3 also has limited memory and no built-in network connectivity (other Uno variants differ). For a Pi client connecting to this cluster from another machine, configure every broker's advertised host listener to use an address reachable from the Pi, not `localhost`; Kafka clients discover all brokers after the initial connection. This lab uses unauthenticated plaintext, so use an isolated trusted network or configure authentication and TLS before broader exposure. Running the full six-node cluster on a Pi is heavy; a single-node lab or a broker on another machine is more practical.
