### TypeORM

```ts
@Module({ imports: [TypeOrmModule.forRoot({ type: 'postgres', url: process.env.DATABASE_URL, autoLoadEntities: true, synchronize: false })] })
export class AppModule {}

@Entity() export class User { @PrimaryGeneratedColumn() id: number; @Column() email: string }
```


