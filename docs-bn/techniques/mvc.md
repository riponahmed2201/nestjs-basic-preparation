### মডেল-ভিউ-কন্ট্রোলার (MVC)

`@Render()` ডেকোরেটর দিয়ে টেমপ্লেট রেন্ডার।

```ts
app.setViewEngine('hbs');

@Get()
@Render('home')
home() { return { title: 'Nest' }; }
```


