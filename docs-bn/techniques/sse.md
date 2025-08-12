### সার্ভার-সেন্ট ইভেন্টস (SSE)

```ts
@Sse('stream')
stream(): Observable<MessageEvent> {
  return interval(1000).pipe(map((n) => ({ data: { n } })));
}
```


