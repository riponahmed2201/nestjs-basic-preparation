### প্রোভাইডারস (Providers)

প্রোভাইডার হল DI কনটেইনারে নিবন্ধিত ক্লাস/ভ্যালু/ফ্যাক্টরি যা অ্যাপের বিভিন্ন জায়গায় ইনজেক্ট করা যায়।

#### ধরণ
- `Class Provider` — `@Injectable()` ক্লাস
- `Value Provider` — কনফিগ কনস্ট্যান্ট
- `Factory Provider` — ফাংশন যা ডায়নামিক ভ্যালু রিটার্ন করে
- `Existing Provider` — অ্যালিয়াস

```ts
@Injectable()
export class UsersService { /* ... */ }

@Module({ providers: [UsersService], exports: [UsersService] })
export class UsersModule {}
```

#### ইনজেকশন
```ts
constructor(private readonly users: UsersService) {}
```

টোকেন কাস্টমাইজ:
```ts
export const TOKEN = Symbol('TOKEN');
@Module({ providers: [{ provide: TOKEN, useValue: { baseUrl: '...' } }], exports: [TOKEN] })
export class ConfigModule {}
``;

#### স্কোপিং
- `Singleton` (ডিফল্ট)
- `Request` scoped
- `Transient`

#### সেরা চর্চা
- পাবলিক API স্পষ্ট করতে মডিউলে `exports` ব্যবহার করুন।
- ইন্টারফেস-ড্রাইভেন ডিজাইন, প্রয়োজন হলে টোকেন-ভিত্তিক ইনজেকশন।


