# React プロジェクト作成

開発用コンテナ内で、React プロジェクトを作成
- 下記コマンドにより、Vite と TypeScript を使用する設定となる
- ⚠️ `/app` 直下でコマンドを実行すること
```bash
bun create vite@latest . --template react-swc-ts
```

作成後、ファイルが自動で追加される  
![image](https://github.com/user-attachments/assets/3401d6c3-0a8e-4fea-999d-4c7dd1c3c44c)

# パッケージ群のインストール

```bash
bun install
```

インストール完了後、起動確認。http://localhost:5173/ へアクセスして画面表示されればOK
```bash
bun run dev
```
