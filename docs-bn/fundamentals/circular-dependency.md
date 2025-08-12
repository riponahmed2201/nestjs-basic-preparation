### সার্কুলার ডিপেনডেন্সি (Circular dependency)

দুই প্রোভাইডার/মডিউল একে অপরের উপর নির্ভর করলে লুপ তৈরি হয়।

#### সমাধান
- ডিজাইন রিফ্যাক্টর; কমন অ্যাবস্ট্রাকশন বের করুন।
- লজিকাল স্তর আলাদা করুন (ডোমেইন → অ্যাপ → ইন্টারফেস)।
- প্রয়োজনে `forwardRef` ব্যবহার:

```ts
@Module({ imports: [forwardRef(() => AuthModule)] })
export class UsersModule {}
```

প্রোভাইডার লেভেলে:
```ts
constructor(@Inject(forwardRef(() => UsersService)) private users: UsersService) {}
```


