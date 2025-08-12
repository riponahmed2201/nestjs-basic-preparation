### সিরিয়ালাইজেশন (Serialization)

`ClassSerializerInterceptor` দিয়ে রেসপন্স শেপ কন্ট্রোল করুন।

```ts
@UseInterceptors(ClassSerializerInterceptor)
export class UsersController {
  @Get(':id') get(@Param('id') id: string) { return new UserEntity(...); }
}

export class UserEntity {
  @Exclude() password: string;
  constructor(partial: Partial<UserEntity>) { Object.assign(this, partial); }
}
```


