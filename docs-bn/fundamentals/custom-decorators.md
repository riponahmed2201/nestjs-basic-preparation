### কাস্টম ডেকোরেটরস (Custom decorators)

ডেকোরেটর মেটাডেটা সেট/রিড করে রিফ্লেকশন-ভিত্তিক ফিচার তৈরি করতে সাহায্য করে।

#### প্যারাম ডেকোরেটর
```ts
export const User = createParamDecorator((data: unknown, ctx: ExecutionContext) => {
  const req = ctx.switchToHttp().getRequest();
  return req.user;
});

@Get('me')
me(@User() user: any) { return user; }
```

#### মেথড/ক্লাস ডেকোরেটর (মেটাডেটা)
```ts
export const Roles = (...roles: string[]) => SetMetadata('roles', roles);

@Roles('admin')
@Get('admin')
findAll() { /* ... */ }
```

#### সেরা চর্চা
- মেটাডেটা কী স্ট্রিং স্থিরভাবে ডিফাইন করুন।
- ডেকোরেটরকে পাতলা রাখুন; লজিক গার্ড/ইন্টারসেপ্টরে রাখুন।


