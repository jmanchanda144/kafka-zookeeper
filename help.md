 docker-compose down -v
 docker-compose up -d


list topics
docker exec kafka kafka-topics --list --bootstrap-server localhost:9092

create topic
 docker exec kafka kafka-topics `
  --create `
  --topic test-topic `
  --bootstrap-server localhost:9092 `
  --partitions 1 `
  --replication-factor 1

docker exec -it kafka kafka-topics --create --topic order-events --bootstrap-server localhost:9092 --partitions 3 --replication-factor 1
docker exec -it kafka kafka-topics --create --topic inventory-events --bootstrap-server localhost:9092 --partitions 3 --replication-factor 1
docker exec -it kafka kafka-topics --create --topic payment-events --bootstrap-server localhost:9092 --partitions 3 --replication-factor 1

producer
docker exec -it kafka kafka-console-producer --topic test-topic --bootstrap-server localhost:9092

consumer
docker exec -it kafka kafka-console-consumer --topic test-topic --from-beginning --bootstrap-server localhost:9092

delete
docker exec kafka kafka-topics --delete --topic test-topic --bootstrap-server localhost:9092


✅ Step 1 — Create Topic (Correct Way Inside Container)

Run this:

docker exec -it kafka bash


Now inside container run:

kafka-topics \
  --create \
  --topic order-events \
  --bootstrap-server localhost:9092 \
  --partitions 3 \
  --replication-factor 1


You should see:

Created topic order-events.


Now verify:

kafka-topics --list --bootstrap-server localhost:9092


You should see:

order-events


Exit:

exit

🧠 Important Note (Windows + Docker Networking)

Inside container:

localhost:9092


works because you're already inside Kafka container.

From your Spring Boot app (outside container):

localhost:9092


works because you exposed port 9092.

Your config is correct:

KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092


Good for local dev.

🧪 Step 2 — Quick Manual Test (Optional but Powerful)

Produce message manually:

Inside container:

kafka-console-producer \
  --topic order-events \
  --bootstrap-server localhost:9092


Type:

hello


Press Enter.

Then open another terminal:

docker exec -it kafka bash


Run consumer:

kafka-console-consumer \
  --topic order-events \
  --bootstrap-server localhost:9092 \
  --from-beginning


You should see:

hello


Now you KNOW Kafka works.


docker ps
docker exec -it kafka bash
kafka-topics --create --topic payment-events --bootstrap-server localhost:9092 --partitions 3 --replication-factor 1

Created topic inventory-events.
kafka-topics --list --bootstrap-server localhost:9092
__consumer_offsets
inventory-events
order-events
