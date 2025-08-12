### টাইপস ও প্যারামিটারস

DTO থেকে স্কিমা; `@ApiProperty()` দিয়ে হিন্ট দিন।

```ts
export class CreateUserDto {
  @ApiProperty({ example: 'john@example.com' })
  email: string;
}
```


