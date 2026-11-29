# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
    [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
    [tool call]   aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets overview', 'topics': ['general']})
    [tool call]   glossary_search_glossary({'query': 'S3'})
- 気づき・疑問：
    モデルはAWSのドキュメントを日本語で検索した後、英語で再検索し、S3バージョニングに関する記述を取得した。最終回答には参照番号が付いていたが、対応する出典の一覧がなく、各文がどの資料の記述に基づくのかは実行ログから確認できなかった。また、[tool return]にて「用語集に「S3」は見つかりませんでした。」と返答したが、回答の末尾には「関連する回：第1回（または関連するストレージ・AWS関連の回）」と記載されていた。講座の用語集 data/glossary.json には「S3」や「AWS」の記載がなく、第1回と結びつけた理由も確認できなかった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル： 発展
- やったこと：普段使っているCodexを対象に、MCPサーバーの設定方法を公式ドキュメントで調べ、演習の `app/mcp_servers.json` と比較した。
  - 調査日：2026年11月29日
  - 参照：[OpenAI公式ドキュメント「Model Context Protocol」](https://developers.openai.com/codex/mcp/)

- 結果：

  | 比較項目 | 演習のエージェント | Codex |
  | --- | --- | --- |
  | 設定を書く場所 | `app/mcp_servers.json` にJSON形式で書く。 | ユーザー設定の `~/.codex/config.toml`、またはプロジェクト内の `.codex/config.toml` にTOML形式で書く。 |
  | コマンドで起動する方法 | `mcpServers` 内の `fetch` に、`command` で `uvx` を、`args` で起動時の引数を指定する。 | `[mcp_servers.fetch]` の下に `command = "uvx"` と `args` を書く。 |
  | URLで接続する方法 | `mcpServers` 内の `aws` に、`url` でAWS Knowledgeの接続先を指定する。 | `[mcp_servers.aws]` の下に `url = "https://knowledge-mcp.global.api.aws"` と書く。 |
  | 設定が有効になる範囲 | `app/mcp_agent.py` が設定ファイルを読み込んだときに有効になる。 | ユーザー設定はプロジェクトをまたいで使える。プロジェクト設定は、そのプロジェクトを信頼済みにすると有効になる。 |

- 気づき・疑問：演習で学んだ「手元で起動するなら `command`、外部で動いているサーバーに接続するなら `url`」という考え方は、Codexにも当てはまった。Codexではさらに、同じAWS Knowledgeサーバーでも、設定を書く場所によって、講座のプロジェクトだけで使うか、ほかのプロジェクトでも使うかを選べることが分かった。

