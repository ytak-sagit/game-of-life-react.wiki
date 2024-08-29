# 手順

以下の通りに進めればOK（`bun` での読み替えは必要）
- [【React】Create React AppへのTailwind CSS導入手順](https://qiita.com/wsigma21/items/a897fc58f13c13408048)

1. TailwindCSS インストール
2. 設定ファイルの追加
3. 設定ファイルへのパスの追記
4. `index.css` への設定追加

## 1. TailwindCSS インストール

```bash
$ bun add -d tailwindcss
bun add v1.1.25 (fe62a614)

installed tailwindcss@3.4.10 with binaries:
 - tailwind
 - tailwindcss

90 packages installed [5.17s]
$ 
```

## 2. 設定ファイルの追加

`--ts` フラグを追加し、TypeScriptで設定ファイルが生成されるようにする
```bash
$ bunx tailwindcss init --ts

Created Tailwind CSS config file: tailwind.config.ts
$ 
```

プロジェクトディレクトリ直下に `tailwind.config.ts` が生成されていればOK

## 3. 設定ファイルへのパスの追記

```diff
import type { Config } from 'tailwindcss'

export default {
- content: [],
+ content: ['src/**/*.{js,jsx,ts,tsx}'],
  theme: {
    extend: {},
  },
  plugins: [],
} satisfies Config
```

## 4. `index.css` への設定追加

```diff
+ @tailwind base;
+ @tailwind components;
+ @tailwind utilities;
```

# 参考：チートシート

TailwindCSS のクラス名は、以下のサイトを見ると手っ取り早い
- [Tailwind CSS Cheat Sheet](https://www.creative-tim.com/twcomponents/cheatsheet/)
