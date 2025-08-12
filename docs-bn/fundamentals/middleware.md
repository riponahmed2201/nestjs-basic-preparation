### মিডলওয়্যার (Middleware)

এক্সপ্রেস/ফাস্টিফাই লেভেলের ফাংশন যা রিকোয়েস্ট হ্যান্ডলারের আগেই চলে। লগিং, কুকিজ, পার্সিং ইত্যাদিতে কাজে লাগে।

```ts
export class LoggerMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    console.log(req.method, req.originalUrl);
    next();
  }
}

@Module({})
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer.apply(LoggerMiddleware).forRoutes('*');
  }
}
```

#### সেরা চর্চা
- সাইড-ইফেক্ট/আইডেমপোটেন্ট কাজ রাখুন। বিজনেস লজিক নয়।
- রাউট-স্কোপড মিডলওয়্যার ব্যবহার করে পারফরম্যান্স বাঁচান।


