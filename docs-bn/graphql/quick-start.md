### GraphQL — কুইক স্টার্ট

`@nestjs/graphql` + Apollo/Fastify। কোড-ফার্স্ট উদাহরণ:

```ts
@ObjectType()
export class User { @Field() id: string; @Field() email: string }

@Resolver(() => User)
export class UsersResolver {
  @Query(() => [User]) users() { return []; }
}
```


