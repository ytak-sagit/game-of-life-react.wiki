# 手順

以下の通りに進めればOK（`bun` での読み替えは必要）
- [【React】CSS-in-JSのライブラリEmotionを試してみる](https://zenn.dev/kiriyama/articles/630b2547a6ac79)
- [(自称) 日本一わかりやすいemotionのドキュメント](https://qiita.com/cheez921/items/1d13545f8a0ea46beb51)
- [Reactのスタイリングガイド: CSS-in-JS編](https://zenn.dev/minntoko/articles/ffebabfbcc5f92)

1. インストール
2. `tsconfig.json` への設定追加
3. JSX/TSX ファイルへのインポート

---

## 1. インストール

React の場合は `@emotion/react` も必要
```bash
$ bun add @emotion/css @emotion/react
bun add v1.1.25 (fe62a614)

installed @emotion/css@11.13.0
installed @emotion/react@11.13.3

54 packages installed [5.42s]
$ 
```

## 2. `tsconfig.json` への設定追加

※設定当時は `tsconfig.app.json` へ記載されていたため、こちらへ追記した
```diff
{
  "compilerOptions": {
    // : 
    "jsx": "react-jsx",
+   "types": ["@emotion/react/types/css-prop"],
  },
  "include": ["src"]
}
```

## 3. JSX/TSX ファイルへのインポート

- ストリングスタイル
- オブジェクトスタイル

のいずれかで実装する場合は、下記の通りインポートすればOK（「JSX pragma」の記述が必須）
```tsx
/** @jsxImportSource @emotion/react */
import { css } from "@emotion/react";
```
