### এনক্রিপশন ও হ্যাশিং

পাসওয়ার্ডে `bcrypt`/`argon2` ব্যবহার করুন; কখনোই প্লেইন-টেক্সট সংরক্ষণ নয়।

```ts
const hash = await argon2.hash(password);
const ok = await argon2.verify(hash, candidate);
```

ট্রানজিট সিকিউরিটি: HTTPS বাধ্যতামূলক, সিকিউর কুকি, HSTS।


