### ওভারভিউ (Overview)

নেস্টজেএস অ্যাপ তিনটি স্তরে ভাবা যায়:
1. **Interface Layer**: HTTP/WebSocket/Microservice transport
2. **Application Layer**: Controllers, Pipes, Guards, Interceptors, Filters
3. **Domain Layer**: Providers (Services/Repositories), Entities, Use-cases

#### রানটাইম স্ট্যাক
- প্ল্যাটফর্ম অ্যাডাপ্টার: Express বা Fastify
- রাউটার: ডেকোরেটর-ভিত্তিক `@Controller`, `@Get()` ইত্যাদি
- DI কনটেইনার: প্রোভাইডার রেজলিউশন ও স্কোপিং

#### কনফিগ ফাইল
- `main.ts` বুটস্ট্র্যাপ
- `app.module.ts` রুট মডিউল

#### প্রজেক্ট স্ট্রাকচার (প্রস্তাবিত)
```
src/
  main.ts
  app.module.ts
  common/
  features/
    users/
      users.module.ts
      users.controller.ts
      users.service.ts
      dto/
      entities/
```

#### কী শিখবেন
- রাউটিং, ভ্যালিডেশন, অথ, ক্যাশিং, ডাটাবেস, টেস্টিং, মাইক্রোসার্ভিস, GraphQL, OpenAPI।


