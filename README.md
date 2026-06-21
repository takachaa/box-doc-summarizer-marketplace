# box-doc-summarizer-marketplace

Box上に保存された文書を要約するデモプラグイン [`box-doc-summarizer`](./plugins/box-doc-summarizer) を配布するための Claude Code マーケットプレイスです。

## インストール方法

Claude Code でこのマーケットプレイスを追加し、プラグインをインストールします。

```
/plugin marketplace add takachaa/box-doc-summarizer-marketplace
/plugin install box-doc-summarizer@box-doc-summarizer-marketplace
```

その後 `/plugin` メニューから有効化・無効化を切り替えられます。

## 収録プラグイン

| プラグイン | 説明 |
|------------|------|
| [`box-doc-summarizer`](./plugins/box-doc-summarizer) | Box文書を要約するデモ。コマンド・スキル・コネクタ・エージェントの連携を学べる見本。 |

## リポジトリ構成

```
.
├── .claude-plugin/
│   └── marketplace.json        # マーケットプレイスのマニフェスト
├── plugins/
│   └── box-doc-summarizer/     # プラグイン本体
│       ├── .claude-plugin/plugin.json
│       ├── commands/
│       ├── skills/
│       ├── agents/
│       ├── .mcp.json
│       └── README.md
└── README.md
```

詳細な使い方は [プラグインのREADME](./plugins/box-doc-summarizer/README.md) を参照してください。
