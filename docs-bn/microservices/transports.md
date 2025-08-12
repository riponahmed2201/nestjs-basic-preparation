### ট্রান্সপোর্টস

- Redis: Pub/Sub
- MQTT: IoT মেসেজিং
- NATS: লাইটওয়েট, হাই-থ্রুপুট
- RabbitMQ: কিউ-ভিত্তিক রাউটিং
- Kafka: স্ট্রিমিং/লগ
- gRPC: প্রোটোবাফ, স্ট্রং টাইপিং

```ts
@MessagePattern('sum')
sum(@Payload() data: number[]) { return data.reduce((a, b) => a + b, 0); }
```


