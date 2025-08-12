### OpenAPI — পরিচিতি

`@nestjs/swagger` দিয়ে অটো-জেনারেটেড Swagger UI।

```ts
const config = new DocumentBuilder().setTitle('API').setVersion('1.0').addBearerAuth().build();
const doc = SwaggerModule.createDocument(app, config);
SwaggerModule.setup('docs', app, doc);
```


