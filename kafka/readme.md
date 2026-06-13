```
chmod +x scripts/update_run.sh
docker-compose up -d
```
kcat -C -b 127.0.0.1:9092 -t payrx-core-transfers-topic-local -o beginning

jq -c . message1.json | \
kcat -b localhost:9092 \
-t payrx-core-orders-topic-local \
-P


# list all kafka topics
kcat -b localhost:9092 -L

payrx-core-download-request-topic-local

