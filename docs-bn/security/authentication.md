### অথেন্টিকেশন (Authentication)

Passport স্ট্র্যাটেজি (JWT/Local/OAuth) ব্যবহার।

```ts
@UseGuards(AuthGuard('jwt'))
@Get('me')
me(@Req() req: any) { return req.user; }
```

JWT ইস্যু:
```ts
const token = this.jwt.sign({ sub: user.id });
```


