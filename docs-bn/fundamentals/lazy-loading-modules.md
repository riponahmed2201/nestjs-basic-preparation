### লেজি-লোডিং মডিউলস (Lazy-loading modules)

রানটাইমে প্রয়োজন অনুযায়ী মডিউল লোড করা।

```ts
const { PaymentsModule } = await import('../payments/payments.module');
app.select(AppModule).register(PaymentsModule);
```

ব্যবহার করুন যখন বড় ডিপেনডেন্সি সবসময় দরকার হয় না, বা মাল্টি-টেন্যান্ট কনফিগ।


