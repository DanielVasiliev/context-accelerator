# context-accelerator
In this mono repo there are all the gRPC, REST, Kafka permutations to accelerate context around until all possible permutations are satisfied. Eventually come to an end as a DB record but not before...

## Permutations

| IN | OUT |
|---|---|
| gRPC Server | gRPC Client |
| gRPC Server | REST Client |
| gRPC Server | Kafka Producer |
| gRPC Client | gRPC Server |
| gRPC Client | REST Client |
| gRPC Client | Kafka Producer |
| REST Server | gRPC Client |
| REST Server | REST Client |
| REST Server | Kafka Producer |
| REST Client | gRPC Server |
| REST Client | REST Server |
| REST Client | Kafka Producer |
| Kafka Consumer | gRPC Server |
| Kafka Consumer | REST Server |
| Kafka Consumer | Kafka Producer |
| Kafka Producer | gRPC Server |
| Kafka Producer | REST Server |
| Kafka Producer | Kafka Consumer |
