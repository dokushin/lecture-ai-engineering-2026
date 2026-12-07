# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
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
- STEP 4 の `cloudfront_distribution_id`："E1PCLHGMETSEG5"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T12:43:04.462000+00:00 2026/12/06/[$LATEST]92b4b4d8b5774644b84d5df69683a92c Using model: us.amazon.nova-lite-v1:0
2026-12-06T12:43:05.215000+00:00 2026/12/06/[$LATEST]92b4b4d8b5774644b84d5df69683a92c Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have any questions or need information on a specific topic, feel free to let me know. Whether it's about science, technology, history, or something else, I'm here to help."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 52, "totalTokens": 53, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T12:43:05.224000+00:00 2026/12/06/[$LATEST]92b4b4d8b5774644b84d5df69683a92c REPORT RequestId: 905896fa-3a67-42fb-b931-94751064d48b        Duration: 2607.35 ms    Billed Duration: 2964 ms        Memory Size: 128 MB     Max Memory Used: 90 MB      Init Duration: 356.45 ms
```

- 気づき・疑問：
  - 管理画面で手作業するのではなく、VS Code 上で設計図を書いて `terraform plan` で作成数や権限を事前チェックしてから `apply` で反映する流れが、アプリ開発（SDK など）と同じ感覚で再現性・安全性が高いと実感した。
  - 今回は Codespaces から手動で `plan` / `apply` を行ったが、チーム開発や本番運用では GitHub Actions などの CI/CD にどう組み込んで安全に承認・実行するのかが気になった。
## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
  - `aws logs tail` の出力から、複数回やり取りした際のモデル・時刻・トークン数・実行時間を確認した
  - 公開 URL・Cognito サインアップ画面・未ログイン時 API（`curl`）の挙動から公開範囲を整理した
  - `terraform state list` で実リソース一覧を取得し、構成図の 7 つの役割と対応づけた
  - 会話が長い前提で、Amazon Bedrock（Nova Lite）の推論月額試算を行った
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：
    - 確認時刻：2026-12-06 12:43:04 UTC（JST 21:43:04）、および 13:22:38〜13:23:09 UTC（JST 22:22:38〜22:23:09）
    - 使用モデル：`us.amazon.nova-lite-v1:0`
    - トークン数（`usage`）：
      - 1 回目：入力 1 / 出力 52（計 53）
      - 2 回目：入力 59 / 出力 67（計 126）
      - 3 回目：入力 136 / 出力 512（計 648、`stopReason: "max_tokens"` で上限到達）
      - 4 回目：入力 655 / 出力 124（計 779）
    - 実行時間・メモリ（`REPORT`）：
      - コールドスタート時（1・2 回目）：`Duration: 2607.35 ms`（`Init Duration: 356.45 ms`）、`Duration: 2878.55 ms`（`Init Duration: 265.84 ms`）
      - ウォーム状態（3・4 回目）：`Duration: 2848.63 ms`（512 トークン生成）、`Duration: 1354.46 ms`（124 トークン生成）
      - メモリ：`Memory Size: 128 MB`、`Max Memory Used: 90 MB`
  - **公開範囲**：
    - 画面の URL（CloudFront）：URL を知っていればログイン画面自体は開けるが、ログインしない限りチャット画面・機能は利用できない。
    - サインアップ（Cognito）：画面に新規登録（Create Account）のタブがなく、`allowed_emails` で事前登録されたメールアドレス以外はサインアップもログインもできない。
    - API（API Gateway）：Cognito オーソライザーが毎回のリクエストでトークンを検証するため、未ログイン（トークンなし）で直接 POST しても `401` が返り、Lambda は実行されない。
  - **構成**（`terraform state list` との対応、`data.*` は参照用）：
    - 画面の配信（CDN）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存：`aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend[...]`
    - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API の入口：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`（および CORS 用の `options` / `gateway_response`）
    - アプリの処理：`aws_lambda_function.chat`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`、`aws_lambda_permission.api_gateway`
    - 回答の生成（Bedrock 呼び出し権限）：`aws_iam_role_policy.chat_lambda_bedrock`
    - ログ：`aws_cloudwatch_log_group.chat_lambda`
  - **月額試算**（無料利用枠を引く前）：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 ＝ **20,000 回 / 月**。会話が長い前提として、会話履歴が積み上がった 4 回目の実測値（**入力 655 トークン / 出力 124 トークン**）を 1 回あたりの基準とする。
    - 単価（`us.amazon.nova-lite-v1:0` / `us-east-1`、クロスリージョン推論の追加料金なし）：入力 **$0.06 / 100万トークン**、出力 **$0.24 / 100万トークン**。
    - 計算：
      - 入力：`20,000 × 655 = 13,100,000 トークン（13.1M）` → `13.1 × $0.06 = $0.786`
      - 出力：`20,000 × 124 = 2,480,000 トークン（2.48M）` → `2.48 × $0.24 = $0.5952`
      - **推論の月額合計**：`$0.786 + $0.5952 = $1.3812`（**約 $1.38 / 月**）
    - その他費用・無料枠：Bedrock 以外に Lambda・API Gateway・CloudFront・S3・CloudWatch Logs にも従量課金がかかる。Lambda（月 100 万リクエスト等）や CloudWatch Logs（月 5 GB 等）には常に無料枠、S3 や API Gateway には 12 か月無料枠、CloudFront には条件付き無料枠 / Free プランなどがあるが、本試算は無料枠適用前で算出した。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所：ログ（UTC→JST 変換やトークン推移）と `terraform state list` の役割整理、月額試算の検算、回答文の作成補助。
  - 自分で確かめた範囲：実際のブラウザ画面でのログイン・複数ターンの会話テスト、`curl` による 401 応答の確認、`aws logs tail` および `terraform state list` の実行と出力値の目視確認。
- 気づき・疑問：
  - 会話を続けると過去のやり取りも履歴として毎回入力に含まれるため、1 回目（入力 1 トークン）から 4 回目（入力 655 トークン）へと入力トークンが急増し、長い会話ほど入力側のコストや上限管理が効いてくることが実測ログから分かった。また、3 回目は `stopReason: "max_tokens"`（512 トークン）で回答が途中で切れていた点も確認できた。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
