### কন্ট্রোলারস (Controllers)

কন্ট্রোলার ইনকামিং রিকোয়েস্ট গ্রহণ করে রেসপন্স রিটার্ন করে। রাউটিং ডেকোরেটর ব্যবহার করা হয়।

#### সাধারণ ব্যবহার
```ts
@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Get()
  list() { return this.usersService.list(); }

  @Get(':id')
  find(@Param('id', ParseIntPipe) id: number) { return this.usersService.find(id); }

  @Post()
  create(@Body() dto: CreateUserDto) { return this.usersService.create(dto); }
}
```

#### রাউট ডেকোরেটর
- `@Get() @Post() @Put() @Patch() @Delete()`
- প্যারাম ডেকোরেটর: `@Param() @Query() @Body() @Headers() @Req() @Res()`

#### কনটেন্ট নেগোশিয়েশন
- রিটার্ন ভ্যালু → JSON
- `@Header()` বা `@Res()` দিয়ে কাস্টম রেসপন্স

#### সেরা চর্চা
- বিজনেস লজিক কন্ট্রোলারে নয়, সার্ভিসে রাখুন।
- DTO + Pipes ব্যবহার করে ইনপুট স্যানিটাইজ করুন।
- বড় ফিচারের জন্য সাব-রাউটার হিসেবে আলাদা মডিউল।


