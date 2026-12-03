# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E27H0LT2QCFKE3
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：5 回質問したうちの、1 回目の 3 行です。

```text
2026-12-03T00:41:24.233000+00:00 2026/12/03/[$LATEST]4d9ee2d6784a46ea8fb3d5ed570758a8 Using model: us.amazon.nova-lite-v1:0
2026-12-03T00:41:25.217000+00:00 2026/12/03/[$LATEST]4d9ee2d6784a46ea8fb3d5ed570758a8 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問や相談があれば、遠慮なくどうぞ。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 26, "totalTokens": 33, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T00:41:25.234000+00:00 2026/12/03/[$LATEST]4d9ee2d6784a46ea8fb3d5ed570758a8 REPORT RequestId: aeb368bb-7d23-4886-ba2d-b7dbbb73e86c	Duration: 2748.95 ms	Billed Duration: 3081 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 331.56 ms
```

- 気づき・疑問：plan で作られるものと権限を先に確かめてから apply する流れを体験した。公開された画面で質問すると、長い回答は途中で切れた。AI ツールにログを調べてもらうと、出力が上限の 512 トークン（index.py の maxTokens）に達していた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 で初回デプロイを行い、公開 URL の画面から 5 回質問した。Lambda のログ、`terraform state list`、Bedrock の単価から、下の 4 つを記録した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-03 09:41〜09:42（日本時間）の 5 回の質問は、すべて `us.amazon.nova-lite-v1:0` で処理された（ログの `Using model:`）。トークン数は入力 7〜598、出力 26〜512。Lambda の実行時間（`Duration`）は 1,142〜4,220 ms。5 回目は出力が 512 トークンで `stopReason` が `max_tokens` になり、回答が途中で切れた（`index.py` の `maxTokens` は 512）。共有の Bedrock への切り替え（`Switching`）の行はなかった。
  - 公開範囲：画面の URL は、ログインなしで誰でも開ける（応答は 200）。API は、ログインのトークンがないと 401 になる。サインアップは画面からできない（画面は `hideSignUp`、Cognito は `allow_admin_create_user_only = true`）。ログインできるのは `allowed_emails` に書いた 1 つのアドレスだけ。ログインしないと、質問を送って回答を得ることができない。
  - 構成：`terraform state list` のリソースは 36 個。画面の配信は `aws_cloudfront_distribution.website`、画面ファイルの保存は `aws_s3_bucket.website` と `aws_s3_object` の 4 個、利用者の認証は `aws_cognito_user_pool.chatbot`・`aws_cognito_user_pool_client.chatbot`・`aws_cognito_user.allowed[0]`、API の入口は `aws_api_gateway_rest_api.chatbot` と `aws_api_gateway_authorizer.cognito` など 17 個、アプリの処理は `aws_lambda_function.chat`、回答の生成は Bedrock を呼び出す権限の `aws_iam_role_policy.chat_lambda_bedrock`（Bedrock 側にリソースは作らない）、ログは `aws_cloudwatch_log_group.chat_lambda`。
  - 月額試算：推論の月額は約 1.28 ドル。前提は、利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回、1 回あたり入力 224.4 トークン・出力 210 トークン（上の 5 回の平均）、Nova Lite の単価は 1,000 トークンあたり入力 0.00006 ドル・出力 0.00024 ドル（AWS の料金 API、us-east-1、2026-12-03 に確認）。20,000 ×（224.4 × 0.00006 ＋ 210 × 0.00024）÷ 1,000 = 1.277 ドル。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金と、無料利用枠は含めていない。
- AI ツールを使った箇所と、自分で確かめた範囲：AI ツール（Claude Code）が、コマンドの実行（plan・apply・未ログインの API の確認・ログの取得）、plan の要約、月額試算の計算を行った。自分では、AWS へのログイン、AI ツールが示した plan の要約を読んでの apply の承認、画面でのログインと 5 回の質問を行った。見つけた課題の原因調査と、ログ・401・単価の数字は、AI ツールの報告で確かめた。
- 気づき・疑問：画面を再読み込みすると会話が消えた。AI ツールに調べてもらうと、会話は画面の中にだけあり、質問のたびにそれまでの会話を送り直していた。そのため、会話が続くほど入力トークンが増え（5 回で 7 から 598）、月額の試算も会話の長さで変わると分かった。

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
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
