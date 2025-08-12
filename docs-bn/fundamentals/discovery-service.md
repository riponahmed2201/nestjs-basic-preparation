### ডিসকভারি সার্ভিস (Discovery service)

`@nestjs/core` এর `DiscoveryService` ব্যবহার করে কন্টেইনারে থাকা প্রোভাইডার/মেটাডেটা খুঁজে পাওয়া যায়। প্লাগইন/স্ক্যানার তৈরিতে কাজে লাগে।

```ts
const providers = await this.discovery.getProviders();
```


