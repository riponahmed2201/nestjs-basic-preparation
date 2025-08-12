### ফিল্ড মিডলওয়্যার

```ts
@ObjectType()
class User {
  @Field({ middleware: [async (_, next) => (await next()).toUpperCase()] })
  name: string;
}
```


