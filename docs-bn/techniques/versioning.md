### এপিআই ভার্সনিং (Versioning)

```ts
app.enableVersioning({ type: VersioningType.URI });

@Controller({ path: 'users', version: '1' })
export class UsersV1 {}

@Controller({ path: 'users', version: '2' })
export class UsersV2 {}
```


