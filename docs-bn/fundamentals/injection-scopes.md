### ইনজেকশন স্কোপস (Injection scopes)

প্রোভাইডারের লাইফটাইম নির্ধারণ করে:
- **Singleton**: অ্যাপজুড়ে একটাই ইনস্ট্যান্স (ডিফল্ট)
- **Transient**: প্রতিবার ইনজেক্টে নতুন ইনস্ট্যান্স
- **Request**: প্রতিটি রিকোয়েস্টে আলাদা ইনস্ট্যান্স

```ts
@Injectable({ scope: Scope.REQUEST })
export class RequestScopedService {
  constructor(@Inject(REQUEST) private readonly req: Request) {}
}
```

#### কখন কোনটি
- Singleton: কনফিগ, ক্যাশ, স্ট্যাটলেস সার্ভিস
- Request: ট্রেসিং/ইউজার-কনটেক্সট
- Transient: স্টেটফুল হেল্পার অবজেক্ট


