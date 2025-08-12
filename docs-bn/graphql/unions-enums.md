### ইউনিয়নস ও এনামস

```ts
@ObjectType() class Cat { @Field() meow: string }
@ObjectType() class Dog { @Field() bark: string }
const PetUnion = createUnionType({ name: 'Pet', types: () => [Cat, Dog] });

export enum Role { USER = 'USER', ADMIN = 'ADMIN' }
registerEnumType(Role, { name: 'Role' });
```


