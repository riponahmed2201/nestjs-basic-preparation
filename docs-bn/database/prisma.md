### Prisma

Nest + Prisma Service প্যাটার্ন।

```ts
@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit {
  async onModuleInit() { await this.$connect(); }
}
```


