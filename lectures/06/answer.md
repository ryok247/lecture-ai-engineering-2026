# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`fetch_fetch({'url': 'https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/Versioning.html'})`
- STEP 4 の [tool call]：
  - `aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'S3 versioning'})`
  - `glossary_search_glossary({'query': 'Amazon S3'})`
- 気づき・疑問：
  - 同じAmazon S3のバージョニングについての質問でも、fetch MCPを利用した場合は入力2,633トークン、AWS Knowledge MCPを利用した場合は入力11,175トークンとなり、約4.2倍の差があった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：
  - 普段使用しているCodex CLIのMCP設定方法を公式ドキュメントで調べ、演習で使用したapp/mcp_servers.jsonとの違いを比較した。また、演習で使用したAWS Knowledge MCPサーバーをCodex CLIに登録し、実際にツールを呼び出した。
  - 設定方法の比較

    | 項目 | 演習 | Codex CLI |
    |---|---|---|
    | 設定形式 | JSON | TOML |
    | 設定ファイル | app/mcp_servers.json | ~/.codex/config.toml |
    | ローカルサーバー | command、args | command、args |
    | リモートサーバー | url | url |
    | 設定範囲 | 演習アプリケーション | ユーザー共通・プロジェクト単位 |

  - 以下のコマンドでAWS Knowledge MCPサーバーを登録した。
    - `codex mcp add lecture-aws --url https://knowledge-mcp.global.api.aws`
- 結果：
  - codex mcp listで登録を確認した後、Codexの対話モードからAmazon S3のバージョニングについて質問し、lecture-aws.aws___search_documentationが呼び出され、AWS公式ドキュメントに基づく回答が得られた。
- 気づき・疑問：
  - Codexのセッション終了時にも非キャッシュ入力9,750トークン、キャッシュ済み入力61,440トークン、出力226トークンと表示された。短い質問でもエージェント全体では多くの入力トークンが処理されており、コンテキスト管理が重要だと感じた。ただし、登録ツール数やツールの呼び出し回数も異なるため、何が主な原因なのかは分からなかった。
- 参考資料：
  - 調査日：2026年11月29日
  - https://developers.openai.com/codex/mcp