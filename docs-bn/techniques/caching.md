### ক্যাশিং (Caching)

ইন্টারসেপ্টর-ভিত্তিক ক্যাশ বা `cache-manager` ব্যবহার করুন।

```ts
@UseInterceptors(CacheInterceptor)
@Controller('posts')
export class PostsController {
  @CacheTTL(60)
  @Get() list() { /* ... */ }
}
```

সেরা চর্চা: কী-স্ট্র্যাটেজি, ইনভ্যালিডেশন, Redis স্টোর।


