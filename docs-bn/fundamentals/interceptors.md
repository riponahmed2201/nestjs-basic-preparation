### ইন্টারসেপ্টরস (Interceptors)

ইন্টারসেপ্টর রিকোয়েস্ট/রেসপন্স স্ট্রিমকে র‍্যাপ করে অতিরিক্ত বিহেভিয়ার যোগ করে: লগিং, ক্যাশিং, ম্যাপিং।

```ts
@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  intercept(ctx: ExecutionContext, next: CallHandler) {
    const now = Date.now();
    return next.handle().pipe(tap(() => console.log('Time', Date.now() - now)));
  }
}

@UseInterceptors(LoggingInterceptor)
@Get()
list() { /* ... */ }
```

রেসপন্স ম্যাপিং:
```ts
@Injectable()
export class TransformInterceptor<T> implements NestInterceptor<T, { data: T }> {
  intercept(_: ExecutionContext, next: CallHandler<T>) {
    return next.handle().pipe(map((data) => ({ data })));
  }
}
```

#### সেরা চর্চা
- ভারী কাজের জন্য ক্যাশিং/স্ট্রিমিং ইন্টারসেপ্টর ব্যবহার করুন।
- এরর হ্যান্ডলিং ফিল্টারে রাখুন, ইন্টারসেপ্টরে বেশি লজিক নয়।


