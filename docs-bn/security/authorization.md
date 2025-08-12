### অথরাইজেশন (Authorization)

রোল/পারমিশন চেক গার্ডে রাখুন।

```ts
export const Roles = (...roles: string[]) => SetMetadata('roles', roles);
@UseGuards(RolesGuard)
@Roles('admin')
@Delete(':id') remove() {}
```


