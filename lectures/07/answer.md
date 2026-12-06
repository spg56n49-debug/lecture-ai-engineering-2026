# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`（保存済み plan は 36 件追加で、現在 Terraform state に管理対象 36 件があり、公開 URL と Lambda の動作を確認。apply 時の原文は残っていない）
- STEP 4 の `cloudfront_distribution_id`：`EXV2QA48O7CEM`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Using model: us.amazon.nova-lite-v1:0
Bedrock response: usage={"cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0, "inputTokens": 36, "outputTokens": 50, "totalTokens": 86} stopReason=end_turn [回答本文は省略]
REPORT: Duration: 3037.33 ms  Billed Duration: 3403 ms  Memory Size: 128 MB  Max Memory Used: 90 MB  Init Duration: 364.92 ms
```

- 気づき・疑問：CloudWatch Logs のロググループ自体は存在し、Lambda のログも記録されていた。直近の実行では Nova Lite が使われ、回答が返り、実行時間は約 3 秒だった。ログ全体には `max_tokens` で終了した実行もあったため、回答が途中で切れていないか確認する。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：公開 URL から質問して回答を確認。ログインなしの API 呼び出しが 401 になること、Lambda の実行ログが CloudWatch Logs に記録されることを確認
- 基礎の記録（動作・公開範囲・構成・月額試算）：動作は確認済み。公開 URL は CloudFront で配信し、Cognito で許可された利用者だけがログインできる。API Gateway の `POST /chat` は Cognito 認証を要求し、Lambda が Bedrock の `us.amazon.nova-lite-v1:0` を呼び出す。未認証の POST は 401。**Bedrock 推論の月額試算（無料利用枠適用前）**：ログの1回分を入力36・出力50トークン、教材の例（利用者100人×1日10回×20日＝月20,000回）を前提とした。AWS の [Bedrock 料金表](https://aws.amazon.com/bedrock/pricing/) の Nova Lite オンデマンド単価（入力 $0.06／100万トークン、出力 $0.24／100万トークン）を使うと、20,000 × (36×$0.06 + 50×$0.24) ÷ 1,000,000 ＝ **$0.2832（約 $0.28／月）**。これは短い質問1回のusageを毎回の平均とした推論費のみで、会話履歴が増える場合の入力トークン増加、Lambda・API Gateway・CloudFront・S3・CloudWatch Logs などの料金、税は含まない。Lambda の直近実行は 3.403 秒課金、設定メモリ128 MB（最大使用90 MB）だった
- AI ツールを使った箇所と、自分で確かめた範囲：AI と保存済み plan、設定、ログの見方を確認。AWS CLI で Terraform state の管理対象が 36 件あること、未認証 API の 401、Lambda のモデル名・トークン使用量・実行時間を読み取り専用で確認した。AWS のアカウント ID、メールアドレス、回答本文は記録に含めていない
- 気づき・疑問：直近のログは `end_turn` で終了したが、直近 1 時間には `max_tokens` で終了した実行もあった。推論費は1回分の短い質問を平均として試算したため、実際の利用量に応じて見直し要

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
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`（確認済みの destroy plan を `terraform apply day7-destroy.tfplan` で実行）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<アカウントID>-us-east-1 を削除しました。`
