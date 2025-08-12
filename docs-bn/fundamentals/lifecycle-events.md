### লাইফসাইকেল ইভেন্টস (Lifecycle events)

হুকস:
- `OnModuleInit` / `OnModuleDestroy`
- `OnApplicationBootstrap` / `OnApplicationShutdown`
- `BeforeApplicationShutdown`

```ts
export class AppService implements OnModuleInit, OnModuleDestroy {
  onModuleInit() { /* warm-up */ }
  onModuleDestroy() { /* cleanup */ }
}
```


