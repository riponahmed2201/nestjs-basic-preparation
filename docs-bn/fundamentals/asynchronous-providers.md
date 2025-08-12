### অ্যাসিঙ্ক্রোনাস প্রোভাইডারস (Asynchronous providers)

যখন প্রোভাইডার তৈরি করতে I/O লাগে (ডাটাবেস কানেকশন, সিক্রেট লোড), তখন `useFactory` + `async` ব্যবহার করুন।

```ts
@Module({
  providers: [
    {
      provide: 'DB_CONN',
      useFactory: async (cfg: ConfigService) => {
        return await createConnection(cfg.get('DB_URL'));
      },
      inject: [ConfigService],
    },
  ],
  exports: ['DB_CONN'],
})
export class DatabaseModule {}
```

#### সেরা চর্চা
- টাইমআউট/রিট্রাই কনফিগার করুন।
- বুটস্ট্র্যাপ ফেলিওরের ক্ষেত্রে ফেইল-ফাস্ট করুন।


