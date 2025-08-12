### ওয়েবসকেটস — গেটওয়েস

```ts
@WebSocketGateway()
export class ChatGateway {
  @WebSocketServer() server: Server;
  @SubscribeMessage('message')
  handle(@MessageBody() body: any) { this.server.emit('message', body); }
}
```


