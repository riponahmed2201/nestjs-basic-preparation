### টেস্টিং

`@nestjs/testing` মডিউল দিয়ে ইউনিট ও ইন্টিগ্রেশন টেস্ট সহজ।

```ts
describe('UsersService', () => {
  let service: UsersService;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [UsersService, { provide: Repo, useValue: mockRepo }],
    }).compile();
    service = module.get(UsersService);
  });

  it('creates', async () => {
    expect(await service.create(dto)).toBeDefined();
  });
});
```

#### সেরা চর্চা
- ইউনিট টেস্টে ডিপেনডেন্সি মক করুন।
- E2E টেস্টে `supertest` ব্যবহার করে HTTP রুট কভার করুন।


