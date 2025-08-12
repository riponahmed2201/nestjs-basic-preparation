### কনফিগারেশন (Configuration)

`.env` ও `ConfigModule` দিয়ে টাইপ-সেফ কনফিগ ম্যানেজ করুন।

```ts
@Module({ imports: [ConfigModule.forRoot({ isGlobal: true })] })
export class AppModule {}

@Injectable()
export class AppService {
  constructor(private readonly cfg: ConfigService) {}
  getDbUrl() { return this.cfg.getOrThrow<string>('DATABASE_URL'); }
}
```

সেরা চর্চা
- `.env.production`/`.env.development` আলাদা রাখুন।
- `getOrThrow` ব্যবহার করে মিসিং কনফিগে তাড়াতাড়ি ফেল করুন।


