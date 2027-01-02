# e-Gov Law MCP Server

Claude Desktop などの MCP クライアントから、[e-Gov 法令 API v2](https://laws.e-gov.go.jp/api/2/swagger-ui/) を使って日本の法令を検索できます。

法令名と条番号がわかっていれば、項や号まで指定して条文を取得できます。条番号がわからないときは、法令の本文をキーワードで検索できます。

> 憲法第9条第2項の条文を見せて

> 労基法で「年次有給休暇」が出てくる条文を探して

## Claude Desktop で使う

Python 3.10 以上と [uv](https://docs.astral.sh/uv/) を使います。

```bash
git clone https://github.com/ryoooo/e-gov-law-mcp.git
cd e-gov-law-mcp
uv sync
```

Claude Desktop の設定ファイルを開きます。

| OS | ファイル |
| --- | --- |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Linux | `~/.config/claude/claude_desktop_config.json` |

`mcpServers` に `e-gov-law` を追加し、`/path/to/e-gov-law-mcp` をクローン先の絶対パスに置き換えてください。
Windows では `C:\\path\\to\\e-gov-law-mcp` のように、バックスラッシュを重ねて書きます。

```json
{
  "mcpServers": {
    "e-gov-law": {
      "command": "uv",
      "args": [
        "run",
        "--directory",
        "/path/to/e-gov-law-mcp",
        "python",
        "run_server.py"
      ]
    }
  }
}
```

起動時に `No module named 'yaml'` と表示されたら、クローン先で `uv sync` を実行してください。
メモリ監視用の `psutil` は任意です。詳しくは [Windows の設定手順](WINDOWS_SETUP.md) を参照してください。

## 条文の検索

`find_law_article` には法令名と条番号を渡します。たとえば、会社法第325条の3を取得する場合の引数は次のとおりです。

```json
{
  "law_name": "会社法",
  "article_number": "325条の3"
}
```

### 条番号の書き方

| 指定する範囲 | `article_number` の例 |
| --- | --- |
| 条 | `192`、`第192条`、`第九条` |
| 枝番号のある条 | `325条の3` |
| 項 | `第9条第2項` |
| 号 | `第9条第2項第1号`、`第2条第1項第3号の2` |

検索対象は法令 XML の本則（`MainProvision`）です。目次や附則に同じ条番号があっても検索結果には含めません。
附則の条文や、号の下の「イ」「ロ」などは指定できません。

### 法令名と略称

「道交法」は「道路交通法」、「労基法」は「労働基準法」として検索します。
使える略称と、法令番号を登録済みの法令は [config/laws.yaml](config/laws.yaml) で確認できます。

法令番号が未登録の場合は、e-Gov で題名を検索します。たとえば「消費税法」を探すときは、題名が一致する「消費税法」を優先し、「消費税法の一部を改正する等の法律」のように名前を含むだけの法令は除外します。
一致する法律がなければ、政令や省令も探します。

取得した法令の題名は `actual_law_title` に入ります。指定した法令名と一致しない場合は、`law_title_verified` が `false` になり、`law_title_warning` に警告が入ります。

### 複数の条文をまとめて取得する

`batch_find_articles` の `law_article_pairs` には、法令名と条番号の組を JSON 文字列にして渡します。

```python
import json

pairs = [
    {"law": "民法", "article": "192"},
    {"law": "憲法", "article": "9"},
]
result = await client.call_tool("batch_find_articles", {
    "law_article_pairs": json.dumps(pairs)
})
```

## MCP ツール一覧

| ツール | 用途 |
| --- | --- |
| `find_law_article` | 法令名と条番号で条文を取得する |
| `batch_find_articles` | 複数の条文をまとめて取得する |
| `search_laws` | 題名などの条件で法令を絞り込む |
| `search_laws_by_keyword` | 法令の本文をキーワードで検索する |
| `get_law_content` | 法令 ID または法令番号で法令の全文を取得する（大きな法令では概要のみの場合あり） |
| `prefetch_common_laws` | よく使う法令をあらかじめ読み込む |
| `get_cache_stats` | キャッシュの利用状況を確認する |
| `clear_cache` | キャッシュを種類別または一括で削除する |

## サーバーの設定

| 環境変数 | 用途 |
| --- | --- |
| `EGOV_API_URL` | API の接続先（既定値は `https://laws.e-gov.go.jp/api/2`） |
| `EGOV_API_TOKEN` | API トークン（通常は不要） |
| `MCP_SERVER_NAME` | MCP クライアントに表示するサーバー名 |
| `LAW_CONFIG_PATH` | 法令番号と略称の設定ファイル（既定値は `config/laws.yaml`） |

法令の分析に使うプロンプトは [prompts/legal_analysis.md](prompts/legal_analysis.md) にあります。

## 開発とテスト

```bash
uv sync --extra dev
uv run --extra dev pytest --cov=src
uv run --extra dev black src/ tests/
uv run --extra dev ruff check src/ tests/
uv run --extra dev mypy src/
```

プルリクエストにはセキュリティテストを追加し、テストカバレッジを 65% 以上に保ってください。
[FastMCP](https://github.com/jlowin/fastmcp) の仕様に沿っていることと、Windows での動作も確認してください。

## ライセンス

[MIT License](LICENSE)
