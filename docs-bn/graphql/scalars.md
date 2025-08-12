### স্কেলার্স (Scalars)

বিল্ট-ইন: `ID`, `String`, `Int`, `Float`, `Boolean`। কাস্টম স্কেলার:

```ts
@Scalar('Date')
export class DateScalar implements CustomScalar<number, Date> {
  parseValue(value: number) { return new Date(value); }
  serialize(value: Date) { return value.getTime(); }
  parseLiteral(ast: ASTNode) { /* ... */ }
}
```


