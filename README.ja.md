# shuji-bonji's Claude Plugins

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

[English](./README.md)

[shuji-bonji](https://github.com/shuji-bonji) が公開する **Claude 拡張 (Skill / MCP server / slash command / sub-agent) の marketplace**。Claude Code と Cowork の両方から `/plugin install` で利用できます。

> Anthropic 公式の [`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official) と同じ form factor。`.claude-plugin/marketplace.json` を catalog として、複数 plugin を category 別にまとめています。

## 立ち位置

```mermaid
graph LR
  user["利用者"] -->|"/plugin marketplace add<br/>shuji-bonji/claude-plugins"| mp[("shuji-bonji/claude-plugins<br/>(このリポジトリ)")]

  mp --> houki[houki category]
  mp --> pdf[pdf category]
  mp --> webspec[web-spec category]
  mp --> quality[quality-tools category]
  mp --> domain[domain-specific category]
  mp --> s1000d[s1000d category]

  houki --> hr["houki-research"]
  houki --> hegov["houki-egov-mcp"]
  houki --> hnta["houki-nta-mcp"]

  pdf --> pspecial["pdf-specialist"]
  pdf --> ppub["pdf-publish"]
  pdf --> ptrust["pdf-trust"]
  pdf --> pread["pdf-read"]
  pdf --> pwriter["pdf-writer-mcp"]
  pdf --> pverify["pdf-verify-mcp"]
  pdf --> hpdf["pdf-reader-mcp"]
  pdf --> pspec["pdf-spec-mcp"]

  webspec --> rfcxml["rfcxml-mcp"]
  webspec --> w3c["w3c-mcp"]
  webspec --> webcompat["web-compat-mcp"]

  quality --> xcomet["xcomet-mcp"]
  quality --> deepl["deepl-glossary-translation"]
  quality --> fact["factcheck"]
  quality --> media["media-literacy-check"]
  quality --> speccomp["spec-compliance-skills"]
  quality --> aidesign["ai-design-advisor"]

  domain --> epsg["epsg-mcp"]
  domain --> ifc["ifc-core-mcp"]
  domain --> rxjs["rxjs-mcp"]

  s1000d --> sbrex["s1000d-brex-mcp"]
  s1000d --> sverify["s1000d-verify-mcp"]
  s1000d --> sreader["s1000d-reader-mcp"]
  s1000d --> swriter["s1000d-writer-mcp"]
  s1000d --> se2s1000d["experience-to-s1000d"]
  s1000d --> ss1000dpublish["s1000d-publish"]
  s1000d --> ss1000dreview["s1000d-review"]
  s1000d --> ss1000dtranslate["s1000d-translate"]

  classDef live fill:#d4edda,stroke:#28a745
  class hr,hegov,hnta,pspecial,ppub,ptrust,pread,pwriter,pverify,hpdf,pspec,rfcxml,w3c,webcompat,xcomet,deepl,fact,media,speccomp,aidesign,epsg,ifc,rxjs,sbrex,sverify,sreader live
```

> 図は構成のみを示します。**version は下の一覧表と `.claude-plugin/marketplace.json` が出所**です（同じ数値を 3 か所に書くと必ず乖離するため、図からは外しています）。

## 収録済み plugin

| plugin                                                                                  | 種別                | category        | version | repo                                     |
| --------------------------------------------------------------------------------------- | ------------------- | --------------- | ------- | ---------------------------------------- |
| [houki-research](https://github.com/shuji-bonji/houki-research-skill)                   | Skill               | houki           | v0.21.4 | `shuji-bonji/houki-research-skill`       |
| [houki-egov-mcp](https://github.com/shuji-bonji/houki-egov-mcp)                         | MCP                 | houki           | v0.22.1 | `shuji-bonji/houki-egov-mcp`             |
| [houki-nta-mcp](https://github.com/shuji-bonji/houki-nta-mcp)                           | MCP                 | houki           | v0.28.0 | `shuji-bonji/houki-nta-mcp`              |
| [pdf-specialist](https://github.com/shuji-bonji/pdf-specialist-plugin)                  | Agent + MCP + Skill | pdf             | v0.7.2  | `shuji-bonji/pdf-specialist-plugin`      |
| [pdf-publish](https://github.com/shuji-bonji/pdf-publish-skill)                         | Skill               | pdf             | v0.10.0  | `shuji-bonji/pdf-publish-skill`          |
| [pdf-trust](https://github.com/shuji-bonji/pdf-trust-skill)                             | Skill               | pdf             | v0.10.0  | `shuji-bonji/pdf-trust-skill`            |
| [pdf-read](https://github.com/shuji-bonji/pdf-read-skill)                               | Skill               | pdf             | v0.3.0  | `shuji-bonji/pdf-read-skill`             |
| [pdf-writer-mcp](https://github.com/shuji-bonji/pdf-writer-mcp)                         | MCP                 | pdf             | v0.37.0 | `shuji-bonji/pdf-writer-mcp`             |
| [pdf-verify-mcp](https://github.com/shuji-bonji/pdf-verify-mcp)                         | MCP                 | pdf             | v0.38.0 | `shuji-bonji/pdf-verify-mcp`             |
| [pdf-reader-mcp](https://github.com/shuji-bonji/pdf-reader-mcp)                         | MCP                 | pdf             | v0.39.0 | `shuji-bonji/pdf-reader-mcp`             |
| [pdf-spec-mcp](https://github.com/shuji-bonji/pdf-spec-mcp)                             | MCP                 | pdf             | v0.14.0  | `shuji-bonji/pdf-spec-mcp`               |
| [rfcxml-mcp](https://github.com/shuji-bonji/rfcxml-mcp)                                 | MCP                 | web-spec        | v0.6.53 | `shuji-bonji/rfcxml-mcp`                 |
| [w3c-mcp](https://github.com/shuji-bonji/w3c-mcp)                                       | MCP                 | web-spec        | v0.3.0  | `shuji-bonji/w3c-mcp`                    |
| [web-compat-mcp](https://github.com/shuji-bonji/web-compat-mcp)                         | MCP                 | web-spec        | v0.3.0  | `shuji-bonji/web-compat-mcp`             |
| [xcomet-mcp](https://github.com/shuji-bonji/xcomet-mcp-server)                          | MCP                 | quality-tools   | v0.7.0  | `shuji-bonji/xcomet-mcp-server`          |
| [deepl-glossary-translation](https://github.com/shuji-bonji/deepl-glossary-translation) | Skill               | quality-tools   | v0.1.0  | `shuji-bonji/deepl-glossary-translation` |
| [factcheck](https://github.com/shuji-bonji/factcheck-skill)                             | Skill               | quality-tools   | v0.1.0  | `shuji-bonji/factcheck-skill`            |
| [media-literacy-check](https://github.com/shuji-bonji/media-literacycheck-skill)        | Skill               | quality-tools   | v0.1.0  | `shuji-bonji/media-literacycheck-skill`  |
| [spec-compliance-skills](https://github.com/shuji-bonji/spec-compliance-skills)         | Skill               | quality-tools   | v0.1.0  | `shuji-bonji/spec-compliance-skills`     |
| [ai-design-advisor](https://github.com/shuji-bonji/ai-design-advisor)                   | Skill               | quality-tools   | v0.1.3  | `shuji-bonji/ai-design-advisor`          |
| [epsg-mcp](https://github.com/shuji-bonji/epsg-mcp)                                     | MCP                 | domain-specific | v0.10.1 | `shuji-bonji/epsg-mcp`                   |
| [ifc-core-mcp](https://github.com/shuji-bonji/ifc-core-mcp)                             | MCP                 | domain-specific | v0.3.0  | `shuji-bonji/ifc-core-mcp`               |
| [rxjs-mcp](https://github.com/shuji-bonji/rxjs-mcp-server)                              | MCP                 | domain-specific | v0.6.0  | `shuji-bonji/rxjs-mcp-server`            |
| [s1000d-brex-mcp](https://github.com/shuji-bonji/s1000d-brex-mcp)                      | MCP                 | s1000d          | v0.15.0  | `shuji-bonji/s1000d-brex-mcp`            |
| [s1000d-verify-mcp](https://github.com/shuji-bonji/s1000d-verify-mcp)                  | MCP                 | s1000d          | v0.20.0  | `shuji-bonji/s1000d-verify-mcp`          |
| [s1000d-reader-mcp](https://github.com/shuji-bonji/s1000d-reader-mcp)                  | MCP                 | s1000d          | v0.27.0  | `shuji-bonji/s1000d-reader-mcp`          |
| [s1000d-writer-mcp](https://github.com/shuji-bonji/s1000d-writer-mcp)                  | MCP                 | s1000d          | v0.21.0  | `shuji-bonji/s1000d-writer-mcp`          |
| [experience-to-s1000d](https://github.com/shuji-bonji/experience-to-s1000d-skill)      | Skill               | s1000d          | v0.1.10  | `shuji-bonji/experience-to-s1000d-skill` |
| [s1000d-publish](https://github.com/shuji-bonji/s1000d-publish-skill)                  | Skill               | s1000d          | v0.11.0  | `shuji-bonji/s1000d-publish-skill`       |
| [s1000d-review](https://github.com/shuji-bonji/s1000d-review-skill)                    | Skill               | s1000d          | v0.1.7  | `shuji-bonji/s1000d-review-skill`        |
| [s1000d-translate](https://github.com/shuji-bonji/s1000d-translate-skill)              | Skill               | s1000d          | v0.1.6  | `shuji-bonji/s1000d-translate-skill`     |

> `pdf-trust`（受入監査）は `pdf-verify-mcp` を、`pdf-publish`（送り出し）は `pdf-writer-mcp` を、`pdf-read`（読み取り）は `pdf-reader-mcp`（**v0.15.1+ 推奨**）を必須の前提 MCP とします（いずれも marketplace 収録済み）。受入・納品・読み取りを分担する 3 つの Skill なので、用途に応じて必要な MCP と一緒に install してください。

### 利用上の注意

install の前に確認することと、plugin ごとの前提条件・既知の不具合をまとめています。変更の経緯と詳しい中身は [docs/NOTES.ja.md](./docs/NOTES.ja.md) に分けました。

#### 全 MCP 共通

- **Node.js の版で起動できるかどうかが決まります**（MCP server は `npx` で起動するため）。

  | 必要な Node | 対象                                                                                                                      |
  | ----------- | ------------------------------------------------------------------------------------------------------------------------- |
  | 20 以上     | `pdf-reader-mcp` / `pdf-verify-mcp` / `pdf-writer-mcp` / `pdf-spec-mcp`                                                   |
  | 22 以上     | `houki-egov-mcp` / `houki-nta-mcp` / `rfcxml-mcp` / `w3c-mcp` / `web-compat-mcp` / `xcomet-mcp` / `epsg-mcp` / `rxjs-mcp` / `s1000d-brex-mcp` / `s1000d-verify-mcp` / `s1000d-reader-mcp` / `s1000d-writer-mcp` |
  | 22.12 以上  | `ifc-core-mcp`                                                                                                            |

  Node 20 は 2026-04-30 に EOL を迎えています。Node 22 以上を要件とする 12 本は Node 20 では起動しません。

- **MCP SDK v2 への移行は 2026-09-07 に 13 本すべてで完了しました。** ツール名と引数を宣言どおりに渡している限り、`npx` で使う側に作業はありません。自前のクライアントから直接呼んでいる場合は、引数の検証とエラーの返り方が変わるので [docs/NOTES.ja.md](./docs/NOTES.ja.md#mcp-sdk-v2-への移行) を確認してください。

#### s1000d-brex-mcp / s1000d-verify-mcp / s1000d-reader-mcp / s1000d-writer-mcp（S1000D Stack）

- S1000D® の仕様書・XML スキーマ（XSD）・既定 BREX・公式サンプルは、利用条件により再配布できないため同梱していません。利用者ご自身で [s1000d.org](https://s1000d.org/) から配布物を入手し、展開したフォルダー（XML Schema Package の zip も展開しておく）を環境変数 `S1000D_SPEC_DIR` で、プロジェクトの CSDB（データモジュールのフォルダー）を `S1000D_CSDB_DIR` で指定してから使ってください。plugin の `mcpServers` は環境変数を設定しません。Claude Code は起動したシェルの環境変数を引き継いで渡しますが、Claude Desktop は plugin のサーバーに環境変数を渡しません。その場合は `~/.config/s1000d-stack/config.json` に `{"specDir": "/絶対パス", "csdbDirs": ["/絶対パス"]}` と書いてください。環境変数が無いとき、サーバーはこの設定ファイルを読みます（0.3.0 以降）。
- 4 本の分担は、BREX の説明と照合が `s1000d-brex-mcp`、XSD 検証・BREX 照合・参照の解決を 1 つの検証状態にまとめるのが `s1000d-verify-mcp`、本文を構造として読み適用性を判定するのが `s1000d-reader-mcp`、LLM に XML を書かせずに構造化した下書きからデータモジュールを組み立てて検証し、候補が 1 つに決まる修正だけを適用するのが `s1000d-writer-mcp`（`write: true` を渡したときだけ書き込む）です。どれも S1000D への準拠は判定しません。使い方は [学習サイト](https://shuji-bonji.github.io/s1000d-stack/ja/)（日本語）を参照してください。

#### pdf-trust（受入監査・前提は `pdf-verify-mcp`）

- **`pdf-verify-mcp` は v0.21.0 以上**を推奨します。
- v0.14.0 以前は DocTimeStamp の検証が一律 INDETERMINATE になります（v0.14.2 で修正）。長期保存（B-LTA・電帳法）の監査は v0.14.2 以上で行ってください。
- v0.14.2 以前はリビジョンチェーンを完全なものとして報告します（v0.15.0 で修正）。全履歴を約束する監査（`legal` / `medical` プロファイル、署名後の改変が争点の契約書）は v0.15.0 以上で行ってください。
- v0.15.1〜v0.16.0 は判定ではなく**報告書に書ける内容**が変わります。pdf-trust は v0.6.0 以上が対応済みです。
- v0.21.0 で `verify_signatures` と `detect_pades_level` の JSON の最上位が配列から辞書になりました。直接呼んでいる場合は `.signatures` / `.levels` を挟んでください。
- v0.26.1 から、暗号化された文書の PDF/A 検証は veraPDF に渡さず `ENCRYPTED_PDF` を返します（それまでは `INTERNAL_ERROR`）。veraPDF が結果を返さなかったときは `VERAPDF_NO_RESULT` です。
- **v0.27.0 と v0.28.0 で `verify_signatures` と `evaluate_policy` の判定が変わります。** 失効した署名者証明書は、タイムスタンプが失効より前を示すときだけ `revoked_after_validation_time`（`use_with_caution`）になり、それ以外は `invalid` ではなく `indeterminate` になります。v0.28.0 からは、既定で 24 時間より古い失効情報を `good` の根拠にしません。pdf-trust は v0.8.1 以上が対応済みです。
- v0.29.0 から JSON の応答を文字数で切らなくなりました。代わりに配列ごとに件数の上限があり、超えたときは `signaturesTruncated` などの `{ returned, total }` が付きます。pdf-trust は v0.8.2 以上が読み分けます。

#### pdf-publish（送り出し・前提は `pdf-writer-mcp`）

- PDF/A-3b の器付け（`ensure_pdfa`）は v0.15.0 から、PDF/A-4・PDF/A-4f と PDF 2.0 出力は v0.16.0 からです（CSV や JSON を添付した文書は `pdfa-4` ではなく `pdfa-4f` を名乗ります）。
- v0.17.0 から `ensure_pdfa` が `declarationRisks` を返し、測ると落ちると分かっている宣言（現状はフォント未埋め込み）を名指しします。
- v0.21.1 から、`ensure_tagged` は成功したときにも「PDF/UA-1 の宣言を書いただけで、適合は測っていない」という警告を `warnings` に入れて返します。適合の判定は `pdf-verify-mcp` の `validate_conformance`（`flavour: "pdfua-1"`）で行ってください。
- v0.14.0 以前は Markdown 生成時に `snake_case` の `_` が無警告で消えます（v0.14.1 で修正）。
- v0.18.0 以前は、`%PDF-` が 0 バイト目から始まらない入力に `preserveSignatures: true` を掛けると壊れたファイルを書きます（v0.19.0 で修正）。

#### pdf-read（読み取り・前提は `pdf-reader-mcp`）

- **`pdf-reader-mcp` は v0.15.1 以上、Skill は `pdf-read` v0.2.0 以上**を推奨します。
- v0.14.0 でテキストを返すツールの出力の形が変わりました（`scope` の追加、`read_text` / `read_url` は `{ scope, pages }` を返す）。`read_url` の全入力エラーと `render_page` のハングもここで直っています。`pdf-read` v0.2.0 以上・`pdf-publish` v0.7.0 以上なら対応済みです。
- v0.15.0 で `inspect_structure` の `objectStats.byType` と `catalog[].type` が pdf-lib のクラス名から COS 型名に変わりました。この値を読んでいる呼び出し側は直してください。
- v0.15.0 から、鍵が導ける暗号化文書は復号して読みます。v0.15.1 で、`summarize` が返す次の一手（`next`）の助言が観測と一致するようになりました。

#### pdf-spec-mcp

- ISO 32000 仕様 PDF は利用者が用意し、環境変数 `PDF_SPEC_DIR` で配置先を指定してください。
- 収録対象は PDF 関連の 17 文書です。PDF/A（ISO 19005）と PAdES（ETSI EN 319 142）は収録していません（`list_specs` の `coverage.gaps`）。この 2 つについて検索が当たらなくても、要件が無いという意味ではありません。
- v0.5.0 から検索索引をディスクにキャッシュします（約 18 MB。`PDF_SPEC_CACHE_DIR` で移動、`PDF_SPEC_CACHE=off` で無効）。`npx -y @shuji-bonji/pdf-spec-mcp@latest --build-cache` で事前構築できます。

#### xcomet-mcp

- xCOMET を導入したローカル Python 環境が必要です。
- 環境変数 `XCOMET_PYTHON_PATH` は v0.6.3 から任意です（未設定なら自動検出）。

#### w3c-mcp

- v0.2.0 で `get_spec_dependencies` を削除しました（上流に依存データが無く、常に空配列を返していたため。`get_w3c_spec` を使ってください）。

## インストール

### Claude Code (個人ユーザー)

```bash
# 1. marketplace を登録 (初回のみ)
/plugin marketplace add shuji-bonji/claude-plugins

# 2. plugin を install
# 例: 日本の法令調査 = 条文と通達を 1 回の導入で引く
#     houki-research v0.7.0 以上は houki-egov-mcp と houki-nta-mcp も一緒に入ります
/plugin install houki-research@shuji-bonji
#     入れたあと、通達を数分で試すなら別ターミナルで（全部入りは約 100 分）:
#       npx -y @shuji-bonji/houki-nta-mcp --quickstart

# 例: PDF 信頼性監査 = 受け取った PDF を監査する (pdf-verify-mcp が必須)
/plugin install pdf-verify-mcp@shuji-bonji
/plugin install pdf-trust@shuji-bonji

# 例: PDF 品質ゲート付き納品 = 送り出す PDF を保証する
/plugin install pdf-writer-mcp@shuji-bonji
/plugin install pdf-verify-mcp@shuji-bonji
/plugin install pdf-publish@shuji-bonji
/plugin install pdf-reader-mcp@shuji-bonji

# 例: 読み取りパイプライン = 大きな PDF・読めない PDF から必要な箇所を取り出す
/plugin install pdf-reader-mcp@shuji-bonji   # 必須基盤 (v0.15.1+ 推奨)
/plugin install pdf-read@shuji-bonji
```

### Cowork (個人ユーザー)

個人 Cowork は marketplace URL の追加 UI を持たないため、各 plugin の `.plugin` ファイルを直接アップロードしてください。

1. 各 plugin リポジトリの Releases から `.plugin` ファイルをダウンロード
   例: [houki-research-skill releases](https://github.com/shuji-bonji/houki-research-skill/releases)
2. Claude Desktop → Cowork タブ → サイドバーの **Plugins** → **「Upload plugin」** から選択
3. 有効化

### Cowork Enterprise (組織管理者向け)

組織内で配布する場合は、本 marketplace URL を Organization Settings に登録できます。

1. Organization Settings → Plugins → **「Add plugin」** → Source: **GitHub**
2. URL: `https://github.com/shuji-bonji/claude-plugins`
3. per-user provisioning / auto-install をチームに設定

詳細: [Manage Claude Cowork plugins for your organization](https://support.claude.com/en/articles/13837433-manage-claude-cowork-plugins-for-your-organization)

## category の方針

| category          | 用途                                                                       | 例                                |
| ----------------- | -------------------------------------------------------------------------- | --------------------------------- |
| `houki`           | 日本の法令・通達を出典つきで引く（税務・労務の下調べ、実装前の法令の確認） | houki-research, houki-egov-mcp 等 |
| `pdf`             | PDF の読み取り・生成と納品・真正性検証・信頼性監査                         | pdf-trust, pdf-verify-mcp 等      |
| `web-spec`        | Web 標準・RFC の参照                                                       | rfcxml-mcp, w3c-mcp 等            |
| `quality-tools`   | 翻訳評価・ファクトチェック・仕様準拠                                       | xcomet-mcp, factcheck 等          |
| `domain-specific` | 特定ドメイン (測地・BIM・RxJS)                                             | epsg-mcp, ifc-core-mcp, rxjs-mcp  |
| `s1000d`          | S1000D® の技術文書を読む・BREX に照合する・検証する・作る（[S1000D Stack](https://shuji-bonji.github.io/s1000d-stack/ja/)） | s1000d-brex-mcp, s1000d-verify-mcp 等 |

## ディレクトリ構成

```
claude-plugins/
├── .claude-plugin/
│   └── marketplace.json    # plugin catalog (Anthropic 標準仕様)
├── scripts/
│   └── marketplace-version-check.mjs  # marketplace.json の版と各 repo の plugin.json を照合する
├── docs/
│   ├── NOTES.md            # 利用上の注意（詳細・英語版）
│   └── NOTES.ja.md         # 利用上の注意（詳細）
├── README.md               # 英語版
├── README.ja.md            # このファイル
└── LICENSE                 # MIT
```

`node scripts/marketplace-version-check.mjs` で、一覧の版と `/plugin install` で実際に入る版（各 repo の `.claude-plugin/plugin.json`）がずれていないかを確かめられます（`--write` で台帳を GitHub 側に揃えます）。

各 plugin の実体は **本リポジトリには含めず**、元リポジトリ (`source: { source: "github", repo: "..." }`) を参照する形を取ります。これにより：

- 各 plugin のリリース粒度を独立に保てる
- marketplace は薄い catalog として運用できる
- バージョン更新は marketplace.json の version 更新だけで済む

## 関連リンク

- [Anthropic 公式の plugin marketplace ドキュメント](https://code.claude.com/docs/en/plugin-marketplaces)
- [`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official) — 公式 marketplace の構造リファレンス
- [shuji-bonji の GitHub](https://github.com/shuji-bonji)
- [shuji-bonji の npm](https://www.npmjs.com/~shuji-bonji)

## ライセンス

このリポジトリ (marketplace 自体) は MIT ライセンス。各 plugin のライセンスは元リポジトリを参照してください。
