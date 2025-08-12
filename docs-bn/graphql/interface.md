### ইন্টারফেস

```ts
@InterfaceType()
abstract class Node { @Field(() => ID) id: string }

@ObjectType({ implements: Node })
class User extends Node { @Field() email: string }
```


