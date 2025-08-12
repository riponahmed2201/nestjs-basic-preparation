### স্ট্রিমিং ফাইলস (Streaming files)

বড় ফাইল রেসপন্সে স্ট্রিম ব্যবহার করুন।

```ts
@Get('download')
download(@Res() res: Response) {
  createReadStream('large.zip').pipe(res);
}
```


