### Mongoose (MongoDB)

```ts
@Schema() export class User { @Prop({ unique: true }) email: string }
export const UserSchema = SchemaFactory.createForClass(User);
@Module({ imports: [MongooseModule.forRoot(process.env.MONGO_URI), MongooseModule.forFeature([{ name: User.name, schema: UserSchema }])] })
export class AppModule {}
```


