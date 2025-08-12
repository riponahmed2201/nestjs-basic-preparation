### ডায়নামিক মডিউলস (Dynamic modules)

একই মডিউলকে কনফিগারেবল করার প্যাটার্ন। `forRoot()`/`forRootAsync()` মেথডে প্রোভাইডার ইনজেক্ট করা হয়।

```ts
export interface CacheModuleOptions { ttl: number }

@Module({})
export class CacheModule {
  static forRoot(options: CacheModuleOptions): DynamicModule {
    return {
      module: CacheModule,
      providers: [{ provide: 'CACHE_OPTIONS', useValue: options }, CacheService],
      exports: [CacheService],
    };
  }
}
```

#### সেরা চর্চা
- কনফিগ টোকেন আলাদা কনস্ট্যান্টে রাখুন।
- Async কনফিগের জন্য `useFactory` + `inject` ব্যবহার করুন।


