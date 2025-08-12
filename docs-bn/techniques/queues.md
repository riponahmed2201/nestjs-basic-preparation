### কিউস (Queues)

`@nestjs/bull` দিয়ে ব্যাকগ্রাউন্ড জব প্রসেসিং।

```ts
@Module({ imports: [BullModule.forRoot({ redis: { host: 'localhost', port: 6379 } }), BullModule.registerQueue({ name: 'email' })] })
export class AppModule {}

@Processor('email')
export class EmailProcessor {
  @Process('send') async handle(job: Job) { /* ... */ }
}
```


