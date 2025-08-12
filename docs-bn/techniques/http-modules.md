### এইচটিটিপি মডিউলস (HTTP modules)

`@nestjs/axios` দিয়ে বাহ্যিক API কল।

```ts
@Injectable()
export class ApiClient {
  constructor(private readonly http: HttpService) {}
  getUsers() { return this.http.get('/users').pipe(map(r => r.data)); }
}
```


