# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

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
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`：
cloudfront_distribution_id = "E3PPHU27DO6VFO"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401 

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
```text
2026-12-07T06:59:35.309000+00:00 2026/12/07/[$LATEST]5a607809914548cc9f5bfa8df454ea00 Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:59:37.263000+00:00 2026/12/07/[$LATEST]5a607809914548cc9f5bfa8df454ea00 Bedrock response: {"output": {"message": {"content": [{"text": "EC2とは、Amazon Elastic Compute Cloudの略で、Amazon Web Services (AWS) が提供するクラウドコンピューティングサービスです。EC2は、仮想サーバー（インスタンス）をインターネット上で起動し、運用するためのサービスを提供します。\n\n主な特徴は以下の通りです：\n\n1. **柔軟性**: 様々なオペレーティングシステム（Linux、Windowsなど）やハードウェア構成を選択できます。\n2. **スケーラビリティ**: 需要に応じてインスタンスを簡単に追加または削除できます。\n3. **コスト効率**: 従量制課金モデルで、使用した時間に応じて料金がかかる仕組みです。\n4. **セキュリティ**: ネットワーク、アクセス制御、データ暗号化など、様々なセキュリティ機能を提供しています。\n5. **管理の容易性**: AWSマネジメントコンソールやCLIツールを使用して簡単に管理できます。\n\nEC2は、ウェブアプリケーション、データベース、開発環境、大規模データ処理など、多様な用途で使用されています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 227, "totalTokens": 231, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T06:59:37.269000+00:00 2026/12/07/[$LATEST]5a607809914548cc9f5bfa8df454ea00 REPORT RequestId: e89d4a84-bf5e-4c94-8cbb-4730991bf413    Duration: 3763.69 ms    Billed Duration: 4106 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 342.12 ms
```

- 気づき・疑問：
手順どおりに進めてデプロイできましたが、実際にサービスとして提供するには、用途に合ったAWSサービスを選び、利用者やアプリに必要な権限を設定することが大事だと感じました。講義資料や演習の設定ファイルを見直し、それぞれの設定の意味、必要性から、どのような基準でサービスや権限を選ぶのかを理解を深めたいです。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
  - Terraformの `plan` で作成予定のリソースを確認し、`apply` でチャットアプリをAWSにデプロイした。
  - ログイン後に質問を送って回答が返ることと、ログイン前にAPIを呼ぶと `401` が返ることを確認した。Lambdaのログを確認し、トークン数を使って月額の推論費用を試算した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：12月7日15時59分ごろ（日本時間）に「EC2とは？」と質問し、回答が返った。ログでは、使用モデルは Amazon Nova Lite（`us.amazon.nova-lite-v1:0`）、入力は4トークン、出力は227トークン、Lambdaの実行時間は約3.76秒だった。
  - **公開範囲**：ログイン画面はURLから開ける。チャットを利用できるのは事前に登録されたユーザーで、画面から新規登録はできない。未ログインでチャットAPIを呼ぶと `HTTP/2 401` が返った。
  - **構成**：`terraform state list` で、画面ファイルを保存するS3バケット（`aws_s3_bucket.website`）と、画面を配信するCloudFront（`aws_cloudfront_distribution.website`）を確認した。利用者の認証はCognito（`aws_cognito_user_pool.chatbot`）が担い、API Gatewayの認証設定（`aws_api_gateway_authorizer.cognito`）がトークンを確認する。認証後のリクエストはLambda（`aws_lambda_function.chat`）に渡り、LambdaはIAMポリシー（`aws_iam_role_policy.chat_lambda_bedrock`）で許可されたBedrockを呼び出す。実行ログはCloudWatch Logs（`aws_cloudwatch_log_group.chat_lambda`）に記録される。
  - **月額試算**：社内向けに100人が1日10回、月20日使うと仮定し、月20,000回とした。演習の1回分の実測値（入力4・出力227トークン）と、[AWSのオンデマンド単価](https://aws.amazon.com/tw/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/)（100万トークンあたり入力0.06 USD、出力0.24 USD）から、`20,000 × (4 × 0.06 + 227 × 0.24) ÷ 1,000,000 = 1.0944 USD`。Bedrockの推論費用は、無料枠適用前で月約1.09 USDと見積もった。画面配信やAPI、ログなどの費用は別途かかる。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AIは、Terraformのエラーの読み解き、リソースの役割と提出内容の整理、料金の確認と試算に使った。デプロイは自分で行い、planとapplyの出力、ブラウザで返った回答、未ログイン時の `401`、Lambdaのログ、`terraform state list` のリソース一覧を自分で確認した。

- 気づき・疑問：
  - 短い質問でも回答には227トークン使われた。今回は1回分のログから試算したが、会話が続くと履歴も入力に含まれる。実際のサービスでは、利用回数に加えて、やり取りが何往復続くかで費用がどのくらい変わるのか気になった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：
`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
