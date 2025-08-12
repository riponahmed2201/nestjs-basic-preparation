### সাবস্ক্রিপশনস

`graphql-ws` সহ PubSub।

```ts
@Subscription(() => User)
userCreated() { return this.pubsub.asyncIterator('user.created'); }
```


