### মডিউল রেফারেন্স (Module reference)

`ModuleRef` দিয়ে রানটাইমে প্রোভাইডার রিসল্ভ/ইনস্ট্যানশিয়েট করা যায়।

```ts
export class ReportsService {
  constructor(private readonly moduleRef: ModuleRef) {}

  async get(strategyToken: string) {
    const strategy = await this.moduleRef.resolve(strategyToken, undefined, { strict: false });
    return strategy.generate();
  }
}
```

#### ব্যবহারক্ষেত্র
- ডায়নামিক স্ট্র্যাটেজি নির্বাচন
- লেজি ইনিশিয়ালাইজেশন


