# 前提

Bun はビルトインのテストランナー（Jest 互換）を具備している。  
そのため、Bun をインストールした時点でテスト実行が可能。

# 追加設定

テストコード側で `bun:test` モジュールのインポートを行わないとテスト関連の関数が参照できない。  
このモジュール参照には `bun-types` が必要なため、あらかじめインストールしておく。
- 参考: https://github.com/oven-sh/bun/issues/5706

```bash
bun i -d bun-types
```

上記インストール後、`ts-config.json` に設定を追加する。

```json
{
  "compilerOptions": {       // この中に
    "types": ["bun-types"]   // この設定を追加する
  }
}
```

# コマンド

```bash
bun test
```

細かいオプション詳細は、公式ページを参照
- https://bun.sh/docs/cli/test
