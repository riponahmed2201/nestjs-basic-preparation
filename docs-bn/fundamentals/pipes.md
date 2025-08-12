### পাইপস (Pipes)

পাইপ ইনপুট ট্রান্সফর্ম/ভ্যালিডেট করে। DTO ভ্যালিডেশনের জন্য `ValidationPipe` সবচেয়ে প্রচলিত।

```ts
// main.ts
app.useGlobalPipes(new ValidationPipe({ whitelist: true, transform: true }));

// dto
export class CreateUserDto {
  @IsEmail() email: string;
  @IsString() @MinLength(6) password: string;
}

// controller
@Post()
create(@Body() dto: CreateUserDto) { /* ... */ }
```

কাস্টম পাইপ উদাহরণ:
```ts
@Injectable()
export class ParseObjectIdPipe implements PipeTransform<string, Types.ObjectId> {
  transform(value: string) {
    if (!isValidObjectId(value)) throw new BadRequestException('Invalid id');
    return new Types.ObjectId(value);
  }
}
```

#### সেরা চর্চা
- গ্লোবাল `ValidationPipe` ব্যবহার করুন।
- কনভার্সন প্রয়োজন হলে `transform: true` দিন।


