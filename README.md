# itoman-reiki

糸満市例規集（Reiki-Base: <https://www1.g-reiki.net/itoman/>）の公開例規を、1例規1ファイルの Markdown に変換して保存するための PoC（概念実証）基盤です。

> **現状：開発保留中です。** 変換自体は技術的に可能と確認されていますが、クラウド上で自動取得する基盤が成立していません（詳細は [#2 開発保留](https://github.com/YanTKYS/itoman-reiki/issues/2)）。
> このリポジトリの現状は「取得・変換の骨組みと、疎通確認用の手動ワークフローが残っている状態」で、**例規の取得・変換はまだ動作しません**。

## 現状の整理

| 項目 | 状態 | 根拠 |
|---|---|---|
| HTTP クライアント（identifying User-Agent、リクエスト間隔、robots.txt 確認） | 実装済み | `scripts/reiki_sync/http_client.py` |
| HTML → Markdown 変換（見出し・単純な表・複雑な表） | 実装済み | `scripts/reiki_sync/html_to_markdown.py` |
| Markdown / メタデータ JSON の書き出し | 実装済み | `markdown_writer.py`, `store.py` |
| 例規一覧の取得（`listing.fetch_all_refs`） | **未実装**（`NotImplementedError`） | `scripts/reiki_sync/listing.py` |
| 個別例規ページの解析（`parse.parse_detail_page`） | **未実装**（`NotImplementedError`） | `scripts/reiki_sync/parse.py` |
| 疎通確認ワークフロー | あり（手動実行のみ） | `.github/workflows/connectivity-check.yml` |
| テスト・CI | なし | リポジトリ内に該当ファイルなし |
| ライセンスファイル | なし | リポジトリ直下に LICENSE なし |

保留の経緯（[#2](https://github.com/YanTKYS/itoman-reiki/issues/2) の記載）：

- Claude Code Web：外部通信制限により取得不可
- GitHub Actions：一般サイトは 200、Reiki-Base は 403
- ローカル端末：`curl` で取得可能

→ 技術的な Markdown 化は可能だが、クラウド上の自動取得基盤が成立していない。

## 疎通確認の記録（過去の結果）

以下は**過去に記録された結果**であり、現時点の通信可否を保証するものではありません。サイト側の設定や実行環境により結果は変わり得ます。

| 環境 | 結果 | 記録元・確認範囲 |
|---|---|---|
| GitHub Actions（`ubuntu-latest`） | example.com は 200、Reiki-Base は 403 | #2 の記載。Actions の実行履歴には 2026-08-15 13:38 UTC の実行（[run #1](https://github.com/YanTKYS/itoman-reiki/actions/runs/31887735604)）が 1 件のみ存在し、これを指すとみられるが、#2 に実行番号の記載はない。ジョブログは 2026-11-29 時点で取得できず（HTTP 410）、ステータスコードは本 README 作成時に再確認できていない |
| Claude Code Web | 外部通信制限で取得不可 | #2 の記載のみ。実施日・対象 URL・設定は未記録 |
| ローカル端末 | `curl` で取得可能 | #2 の記載のみ。実施日・対象 URL・User-Agent は未記録 |

注意：ワークフローは HTTP ステータスが 2xx 以外でもジョブ自体は成功（緑）になります。結果の判定は実行ログまたは Job Summary の `Verdict` を確認してください。

403 の原因（意図的なアクセス制限か、特定の IP 帯・User-Agent に対する制御か等）は**特定されていません**。

## ディレクトリ構成

```
.
├── requirements.txt                       # Python 依存（requests, beautifulsoup4, lxml, PyYAML）
├── scripts/
│   ├── sync.py                            # 取得・変換の CLI（一覧取得が未実装のため現状は動作しない）
│   ├── probe.py                           # 開発用: 指定 URL の HTML を保存する補助
│   └── reiki_sync/
│       ├── http_client.py                 # PoliteClient（UA 明示・間隔制御・robots.txt 確認）
│       ├── listing.py                     # 一覧ページ解析（未実装）
│       ├── parse.py                       # 個別ページ解析（未実装）
│       ├── html_to_markdown.py            # HTML → Markdown 変換規則
│       ├── markdown_writer.py             # front matter 付き Markdown の書き出し
│       ├── store.py                       # metadata/regulations.json の書き出し
│       └── models.py                      # RegulationRef / RegulationDoc
└── .github/workflows/connectivity-check.yml   # 疎通確認（手動実行のみ）
```

## 利用方法

> 開発は保留中です。以下は実装に即した記録であり、実行を推奨するものではありません。外部サイトへアクセスする操作は、再開時の確認事項（後述）を済ませてから行ってください。

### 依存関係のインストール

```bash
pip install -r requirements.txt
```

必要な Python のバージョンはリポジトリ内で指定されていません（本 README 作成時に Python 3.13 で構文チェックのみ実施）。

### `scripts/sync.py`

```bash
python scripts/sync.py --limit 10
python scripts/sync.py --ids q910RG00000001,q910RG00000002
```

| オプション | 既定値 | 内容 |
|---|---|---|
| `--limit` | 10 | 取得する例規の最大数 |
| `--ids` | なし | カンマ区切りの `source_id` を指定（指定時は `--limit` より優先） |
| `--delay` | 2.0 | リクエスト間の最小秒数 |
| `--out` | `reiki/` | Markdown の出力先 |
| `--metadata` | `metadata/regulations.json` | メタデータ JSON の出力先 |
| `--no-robots` | オフ | robots.txt の確認を省略（コード上は「非推奨」。使用可否は未判断） |

現状は `listing.fetch_all_refs` が `NotImplementedError` を送出するため、コードの読解上は一覧取得の時点で終了し、例規は取得されません（`sync.py` は `NotImplementedError` を捕捉しないため、エラー表示で終了します）。

出力の想定：

- `reiki/<source_id>.md`：YAML front matter（`title`, `source_id`, `source_url`, `type`、取得できた場合は `reiki_number`, `promulgation_date`, `enforcement_date`）＋本文
- `metadata/regulations.json`：`id` 順の一覧（`id`, `title`, `type`, `source_url`, `markdown_file`）
- 出力先ディレクトリはリポジトリ内に未作成で、コミット方針（出力を管理対象にするか）も未決定です。

### `scripts/probe.py`

```bash
python scripts/probe.py <url> <output-file>
```

指定 URL の HTML を 1 件取得して保存する開発用の補助です。`PoliteClient`（間隔 2 秒、robots.txt 確認あり）を使うため、実行すると外部サイトへアクセスします。

### HTML → Markdown 変換の方針

`html_to_markdown.py` の docstring に基づく要約：

- `<h1>`–`<h6>`（または指定クラスの要素）は `#` 見出しにする。
- rowspan / colspan・入れ子のない単純な表は GFM 表にする。
- 複雑な表は構造を壊さないよう HTML のまま残し、装飾属性（style, class など）のみ除去する。
- それ以外は文字列として平坦化し、文言・全角文字は改変しない（HTML ソース上の ASCII 空白の折り畳みのみ）。

### 疎通確認ワークフロー

`.github/workflows/connectivity-check.yml`（`workflow_dispatch` のみ。定期実行・push 契機の実行なし）。

- GitHub Actions の Actions タブから手動で実行する。権限は `contents: read`、タイムアウトは 5 分。
- `https://example.com/` と `https://www1.g-reiki.net/itoman/reiki_menu.html` に `curl` で 1 回ずつアクセスし、HTTP ステータス等を Job Summary に出力する。例規のクロール・変換は行わない。
- 実行すると Reiki-Base へ 1 件アクセスするため、実行は再開判断の後に行ってください。

**点検記録（[#5](https://github.com/YanTKYS/itoman-reiki/issues/5)、2026-12-19）**：ワークフローは変更していません。

- 依存 Action：`uses:` は存在しないため、更新対象なし。
- 実行条件・権限：`workflow_dispatch` のみ、`contents: read` のみ。`checkout` を使わないためトークンは作業ツリーに保存されず、Secrets も参照しない。
- 未信頼入力：式展開は `${{ github.repository }}`（リポジトリ自身の名前）のみで、`env` 経由で渡しており `run` 内へ直接展開していない。
- 今後の実行必要性：#2 のとおり 403 の事実は確認済みで、再実行の必要は当面ない。不要と判断する場合は、Actions タブで当該ワークフローを無効化する案（所有者の判断。本点検では無効化していない）。

## 再開時の確認事項

開発の保留解除は、リポジトリ所有者の判断で行います（本 README は解除を意味しません）。再開する場合は次を確認してください。

1. **アクセスの可否・可否判断の根拠**
   - サイトの利用規約、robots.txt の内容、例規本文の著作権・二次利用の扱い、運営者（自治体・システム提供事業者）への確認要否は、**いずれも未確認**です。
   - Actions で 403 となった原因は未特定です。アクセス制限を回避する方法は採りません。
2. **取得経路の再検討**：クラウド上で自動取得できない場合の代替（ローカル実行など）を、上記 1 の確認結果と合わせて決める。現在の通信可否は、実行して確かめるまで不明です。
3. **未実装部分**：`listing.py`・`parse.py` は実サイトの HTML 構造の確認が必要です（`probe.py` は、そのための補助として作られています）。
4. **運用方針の未決事項**：出力（`reiki/`, `metadata/`）をコミット対象にするか、更新・差分管理の方法、テスト・CI の要否。
5. **ドキュメントとコードの不一致**（コードは変更していません）：
   - `listing.py` / `parse.py` の docstring は「実サイトに対して実装済み」と読めますが、実体は未実装です。
   - ワークフローの `Verdict` 文言に、過去の PR 向けの記述（"in this PR"）が残っています。

## 関連

- [#2 開発保留](https://github.com/YanTKYS/itoman-reiki/issues/2)
- [#3 README 新設](https://github.com/YanTKYS/itoman-reiki/issues/3)
