# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：
  - Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：
  - Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`：
  - E2QICB4C82VS0W

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
  - HTTP/2 401

- STEP 5 の Lambda のログ：

```text
2026-12-06T09:52:56.922000+00:00 2026/12/06/[$LATEST]562579df71eb4cbab782f81d0a78621a Using model: us.amazon.nova-lite-v1:0

2026-12-06T09:53:01.930000+00:00 2026/12/06/[$LATEST]562579df71eb4cbab782f81d0a78621a Bedrock response: （回答本文省略） "stopReason": "max_tokens", "usage": {"inputTokens": 12, "outputTokens": 512, "totalTokens": 524, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}

2026-12-06T09:53:01.943000+00:00 2026/12/06/[$LATEST]562579df71eb4cbab782f81d0a78621a REPORT RequestId: 067b75c0-cb29-4c8f-9c81-778ebfe8fbac Duration: 6674.77 ms    Billed Duration: 6946 ms    Memory Size: 128 MB    Max Memory Used: 92 MB    Init Duration: 270.31 ms
```

- 気づき・疑問：
  - Dev Containersで開発環境自体をコードで管理できることを知った。
  - 同じTerraformコードを使って、受講生全員が独立したAWS環境に同じ構成をデプロイできる点が面白かった。
  - CloudFrontの作成には他のリソースと比較して時間がかかった。
  - Bedrockの直接呼び出しでは利用制限エラーが発生したが、アプリ経由では回答を取得できた。
  - CloudWatchのログから、出力トークン数の上限に達して回答が途中で終了したことを確認できた。

## 宿題

- どこまで進んだか：発展1

- やったこと：
  - 初回デプロイ、月額費用の試算、出力トークン上限の変更と復帰、Gemini APIへの接続変更。

- 基礎の記録：
  - 動作：Nova Liteで回答を取得。入力12トークン、出力512トークン、実行時間6.67秒。
  - 公開範囲：登録済みユーザーのみチャットを利用可能。自由なサインアップは禁止。未認証APIは401。
  - 構成：CloudFront（配信）、S3（保存）、Cognito（認証）、API Gateway（API受付）、Lambda（処理）、Bedrock（推論）、IAM（権限）、CloudWatch（ログ）。
  - 月額試算：
    - 利用者100人 × 1日10回 × 月20日 = 20,000回
    - 入力単価：$0.06 / 100万トークン
    - 出力単価：$0.24 / 100万トークン
    - 20000 × (12 × 0.06 + 512 × 0.24) / 1000000
    - 月額推論費用：$2.472
    - 無料枠適用前。他のAWSサービスの費用は含まない。
    - 参照：https://aws.amazon.com/bedrock/pricing/

- AI ツールを使った箇所と、自分で確かめた範囲：
  - ChatGPTを使って手順の確認、コードの修正案の作成、エラー分析、費用計算を行った。
  - コードの編集、コマンドの実行、動作確認、ログの確認は自分で行った。

- 気づき・疑問：
  - 同じTerraformコードで受講生全員が独立したAWS環境を構築できる点が面白かった。
  - Terraformが既存リソースの状態を確認してから差分を計算する仕組みが興味深かった。
  - Lambdaの変更が短時間で反映されることに驚いた。

### 実装 の記録

- 変更したところと理由：
  - maxTokensを512から1024に変更した。回答の途中終了を改善するため。

- plan の差分：
  - Plan: 0 to add, 1 to change, 0 to destroy.
  - aws_lambda_function.chat の source_code_hash が変更された。

- 変更の前後の結果：

  | 項目 | 変更前 | 変更後 |
  |---|---|---|
  | maxTokens | 512 | 1024 |
  | 出力トークン数 | 512 | 908 |
  | 実行時間 | 6.67秒 | 8.79秒 |
  | stopReason | max_tokens | end_turn |

  - 回答が途中で切れなくなったが、実行時間は増加した。

- 戻し方と、戻した結果：
  - maxTokensを512に戻してplanとapplyを実行した。
  - applyは7秒で完了し、コードハッシュが初回デプロイ時と一致した。

### 発展1 の記録

- 接続先と、使ったモデル：
  - Gemini API（gemini-3.5-flash-lite）

- API の仕様：
  - x-goog-api-keyヘッダーで認証。
  - リクエストはcontents / parts、レスポンスはcandidates / content / partsを使用。

- API キーの渡し方：
  - Codespacesの環境変数からSecrets Managerに保存した。
  - IAMでLambdaに取得権限を付与し、環境変数にはARNを渡した。

- 観測した失敗と、その原因・修正の根拠：
  - Terraformの定義が重複してエラーになったため、重複を削除した。

- 動作の結果：
  - Plan: 1 to add, 1 to change, 0 to destroy.
  - Gemini APIから回答を取得できた。
  - 入力8トークン、出力508トークン。
  - 実行時間：4677.66 ms
  - Finish reason: MAX_TOKENS

- 元に戻した結果：
  - 未実施。

### 発展2 の記録

未実施。

## 片付け

- 片付けの状況：未実施。後日実施予定。