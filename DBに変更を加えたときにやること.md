### backend

prisma.schemaに変更を加えたら、以下を実行してください。
```bash
npx prisma format  # フォーマット＋依存関係を解消してくれる
npx prisma migrate dev
npx prisma generate
```

### frontend

frontendでも型を共通化するために、以下を実行してください。
```bash
npx prisma db pull
npx prisma generate
```