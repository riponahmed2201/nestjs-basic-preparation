### পারফরম্যান্স (Fastify)

Fastify অ্যাডাপ্টার ব্যবহার করে থ্রুপুট বাড়ান।

```ts
const app = await NestFactory.create<NestFastifyApplication>(AppModule, new FastifyAdapter());
```

সেরা চর্চা: HTTP keep-alive, কমপ্রেশন, ক্যাশ, প্রোফাইলিং।


