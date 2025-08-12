### কাস্টম প্রোভাইডারস (Custom providers)

নেস্টজেএস আপনাকে প্রোভাইডার ডিফাইন করার সময় `provide`, `useClass`, `useValue`, `useFactory`, `useExisting`—এই অপশনগুলো দেয়।

```ts
export const CONFIG = Symbol('CONFIG');

@Module({
  providers: [
    { provide: CONFIG, useValue: { baseUrl: 'https://api.example.com' } },
    { provide: 'CACHE_TTL', useValue: 300 },
    { provide: 'HASHER', useClass: BcryptHasher },
    { provide: 'CONN', useFactory: async () => createConnection() },
    { provide: 'ALIAS', useExisting: 'HASHER' },
  ],
  exports: [CONFIG, 'CACHE_TTL', 'HASHER', 'CONN', 'ALIAS'],
})
export class CoreModule {}
```

#### কখন দরকার
- থার্ড-পার্টি লাইব্রেরির ইনস্ট্যান্স ইনজেক্ট করা
- রানটাইম কনফিগ বা অ্যাসিঙ্ক কনস্ট্রাকশন
- একাধিক ইমপ্লিমেন্টেশনকে একটি টোকেনে বাঁধা

#### সেরা চর্চা
- টোকেন হিসেবে `Symbol` ব্যবহার করুন।
- ফ্যাক্টরি প্রোভাইডারে এক্সেপশন ধরুন এবং স্পষ্ট বার্তা দিন।


