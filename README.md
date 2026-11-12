# world-clock

東京・マルセイユ・シアトルの3都市の時刻をまとめて見る世界時計です。どれか1都市で日時を入れると、残りの都市ではその瞬間が何日の何時になるかを曜日つきで表示します。Next.js で作り、Vercel で動かしています。

## 動かし方

```bash
npm install
npm run dev
```

ブラウザで http://localhost:3000 を開きます。都市を変えるときは src/app/page.tsx の一覧を書き換えます。

## ライセンス

MIT Licenseです。詳細は [LICENSE](./LICENSE) を参照してください。
