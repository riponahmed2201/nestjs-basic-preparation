### প্রথম ধাপ (First steps)

#### ইনস্টলেশন
```bash
npm i -g @nestjs/cli
nest new my-app --package-manager npm
```

#### বুটস্ট্র্যাপ
```ts
// src/main.ts
async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  await app.listen(3000);
}
bootstrap();
```

#### কন্ট্রোলার তৈরি
```bash
nest g controller hello
```

```ts
@Controller('hello')
export class HelloController {
  @Get(':name')
  getHello(@Param('name') name: string) { return `Hello ${name}`; }
}
```

#### সার্ভিস/প্রোভাইডার তৈরি
```bash
nest g service hello
```

```ts
@Injectable()
export class HelloService {
  greet(name: string) { return `Hello ${name}`; }
}
```

```ts
@Controller('hello')
export class HelloController {
  constructor(private readonly svc: HelloService) {}
  @Get(':name') get(@Param('name') n: string) { return this.svc.greet(n); }
}
```

#### সেরা চর্চা
- DTO + ValidationPipe ব্যবহার করুন।
- পরিবেশ ভ্যারিয়েবল `.env` এবং `ConfigModule`।
- ইউনিট টেস্ট: `@nestjs/testing`।


