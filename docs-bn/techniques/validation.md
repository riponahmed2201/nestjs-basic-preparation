### ভ্যালিডেশন (Validation)

`class-validator` + `class-transformer` ব্যবহার।

```ts
app.useGlobalPipes(new ValidationPipe({ whitelist: true, transform: true }));

export class SignupDto {
  @IsEmail() email: string;
  @IsString() @MinLength(8) password: string;
}
```

সেরা চর্চা
- DTO আলাদা রাখুন; এন্টিটি মডেল পুনর্ব্যবহার করবেন না।


