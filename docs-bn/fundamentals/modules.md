### মডিউলস (Modules)

মডিউল হল ফিচার-স্লাইসের কন্টেইনার। প্রতিটি মডিউল ডেকোরেটর `@Module()` দিয়ে কনফিগার করা হয়।

```ts
@Module({
  imports: [UsersModule],
  controllers: [AuthController],
  providers: [AuthService],
  exports: [AuthService],
})
export class AuthModule {}
```

#### ইম্পোর্ট/এক্সপোর্ট নিয়ম
- যে প্রোভাইডার অন্য মডিউলে দরকার, সেটি `exports` এ রাখতে হবে।
- কেবল `imports` করা মডিউলের `exports` পাওয়া যায়।

#### গ্লোবাল মডিউল
```ts
@Global()
@Module({ providers: [ConfigService], exports: [ConfigService] })
export class ConfigModule {}
```

#### সার্কুলার ডিপেনডেন্সি
`forwardRef(() => OtherModule)` ব্যবহার করুন অথবা কমন অ্যাবস্ট্রাকশন বের করুন।

#### সেরা চর্চা
- ফিচার-ভিত্তিক ফোল্ডারিং; ক্রস-কাটিং কনসার্ন আলাদা কমন মডিউলে।


