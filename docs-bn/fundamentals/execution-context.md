### এক্সিকিউশন কনটেক্সট (Execution context)

গার্ড/ইন্টারসেপ্টর/ফিল্টারে `ExecutionContext` থেকে বর্তমান ট্রান্সপোর্ট স্পেসিফিক অবজেক্ট পাওয়া যায়।

```ts
const http = context.switchToHttp();
const req = http.getRequest<Request>();
const res = http.getResponse<Response>();
```

অন্য ট্রান্সপোর্ট: `switchToWs()`, `switchToRpc()`।


