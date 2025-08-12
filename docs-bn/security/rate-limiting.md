### রেট লিমিটিং

`@nestjs/throttler` ব্যবহার।

```ts
@Module({ imports: [ThrottlerModule.forRoot({ ttl: 60, limit: 100 })] })
export class AppModule {}

@UseGuards(ThrottlerGuard)
@Get('search')
search() {}
```


