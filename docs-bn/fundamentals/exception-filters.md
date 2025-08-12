### এক্সেপশন ফিল্টারস (Exception filters)

ফিল্টার থ্রো হওয়া এক্সেপশন ক্যাচ করে স্ট্যান্ডার্ড রেসপন্সে কনভার্ট করে।

```ts
@Catch(HttpException)
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const status = exception.getStatus();
    response.status(status).json({
      statusCode: status,
      message: exception.message,
      timestamp: new Date().toISOString(),
    });
  }
}
```

বাইন্ডিং: `@UseFilters(HttpExceptionFilter)` অথবা গ্লোবাল `app.useGlobalFilters(...)`।

#### সেরা চর্চা
- ডোমেইন-নির্দিষ্ট এররকে কাস্টম `HttpException` সাবক্লাস করুন।
- সেনসিটিভ তথ্য রেসপন্সে দেবেন না।


