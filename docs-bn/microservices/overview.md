### মাইক্রোসার্ভিসেস — ওভারভিউ

ট্রান্সপোর্ট: Redis, MQTT, NATS, RabbitMQ, Kafka, gRPC, TCP।

```ts
const app = await NestFactory.createMicroservice(AppModule, { transport: Transport.TCP });
app.listen();
```


