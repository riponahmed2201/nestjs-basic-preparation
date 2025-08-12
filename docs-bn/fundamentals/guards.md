### গার্ডস (Guards)

গার্ড রাউট এক্সিকিউশনের আগে অথরাইজেশন/পারমিশন চেক করে।

```ts
@Injectable()
export class AuthGuard implements CanActivate {
  canActivate(ctx: ExecutionContext) {
    const req = ctx.switchToHttp().getRequest();
    return Boolean(req.user); // উদাহরণস্বরূপ JWT স্ট্র্যাটেজি সেট করলে req.user থাকবে
  }
}

@UseGuards(AuthGuard)
@Get('me')
profile(@Req() req: any) { return req.user; }
```

রোল-ভিত্তিক উদাহরণ:
```ts
export const Roles = (...roles: string[]) => SetMetadata('roles', roles);

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}
  canActivate(ctx: ExecutionContext) {
    const required = this.reflector.get<string[]>('roles', ctx.getHandler());
    if (!required?.length) return true;
    const user = ctx.switchToHttp().getRequest().user;
    return required.some(r => user?.roles?.includes(r));
  }
}
```

#### সেরা চর্চা
- অথেন্টিকেশন ও অথরাইজেশনকে আলাদা গার্ড/স্ট্র্যাটেজিতে ভাগ করুন।
- কম্পোজ করতে `@UseGuards(A, B)` বা গ্লোবাল গার্ড ব্যবহার করুন।


