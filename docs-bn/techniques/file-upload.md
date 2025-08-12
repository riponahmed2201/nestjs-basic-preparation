### ফাইল আপলোড (File Upload)

`multer`/`fastify-multipart`।

```ts
@Post('upload')
@UseInterceptors(FileInterceptor('file'))
upload(@UploadedFile() file: Express.Multer.File) { return { size: file.size }; }
```


