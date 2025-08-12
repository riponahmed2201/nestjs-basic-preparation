### টাস্ক সিডিউলিং (Task scheduling)

`@nestjs/schedule` ব্যবহার করে ক্রন জব চালান।

```ts
@Module({ imports: [ScheduleModule.forRoot()] })
export class AppModule {}

@Injectable()
export class JobsService {
  @Cron('0 * * * * *')
  handleHourly() { /* ... */ }
}
```


