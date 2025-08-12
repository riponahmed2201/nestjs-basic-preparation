### কুকিজ (Cookies)

Express: `cookie-parser`।

```ts
app.use(cookieParser('secret'));

@Get()
set(@Res({ passthrough: true }) res: Response) {
  res.cookie('session', 'token', { httpOnly: true, secure: true });
}
```


