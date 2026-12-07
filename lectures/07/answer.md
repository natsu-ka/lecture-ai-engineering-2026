# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::ACCOUNT_ID:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }


- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`：E2RI1UCYZDFPB0

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
2026-12-07T02:31:18.848000+00:00 2026/12/07/[$LATEST]ad23861989104428924b558db0851bfc Using model: us.amazon.nova-lite-v1:0
2026-12-07T02:31:19.961000+00:00 2026/12/07/[$LATEST]ad23861989104428924b558db0851bfc Bedrock response: {"output": {"message": {"content": [{"text": "日本は東京を事実上の首都としています。東京は日本政府の所在地であり、国の政治、経済、文化の中心地です。日本国憲法には首都を明記している項目はありませんが、慣例として東京が首都と認識されています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 61, "totalTokens": 68, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T02:31:19.969000+00:00 2026/12/07/[$LATEST]ad23861989104428924b558db0851bfc REPORT RequestId: 4deab278-2d3a-42f2-9798-4c457b02286e   Duration: 2869.57 ms    Billed Duration: 3205 ms        Memory Size: 128 MB   Max Memory Used: 90 MB   Init Duration: 335.09 ms


- 気づき・疑問：
Terraformのplanで作成予定のリソースや権限を確認してから、AWSにデプロイする流れを理解できた。
AWSアカウントIDの設定ミスでエラーになったが、原因を確認して修正できた。
また、認証前のAPIアクセスが401で拒否されることや、CloudWatch Logsでモデル・トークン数・実行時間を確認できることを学んだ。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎

- やったこと：Terraformを使用して、Amazon Bedrockを利用するチャットアプリをAWSにデプロイした。
公開URLからログインし、質問への回答、未認証アクセスの拒否、Lambdaのログを確認した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
【動作】
- 2026/12/7 11:31頃（日本時間）に動作確認。
- 使用モデル：Amazon Nova Lite
- 入力トークン：7、出力トークン：61
- Lambda実行時間：2,869.57ms
- 最大メモリ使用量：90MB
- チャット画面から質問し、正常に回答が返ることを確認した。

【公開範囲】
- 画面のURLにはアクセスできるが、チャットの利用にはCognito認証が必要。
- ログインできるのは、Terraformで指定したメールアドレスの利用者のみ。
- 自由なサインアップはできない。
- 未認証でAPIを呼び出すとHTTP 401が返り、アクセスが拒否された。

【構成】
- CloudFront：画面配信
- S3：画面ファイルの保存
- Cognito：利用者認証
- API Gateway：APIの受付と認証
- Lambda：チャット処理
- Bedrock（Amazon Nova Lite）：回答生成
- CloudWatch Logs：実行ログの記録
- S3（state用）：Terraformの管理情報の保存

【月額試算】
利用者100人が1日10回、月20日利用すると仮定し、月間20,000回の質問を想定した。
CloudWatch Logsで確認した1回あたりのトークン数は、入力7、出力61であった。
Amazon Nova Liteの料金を、入力100万トークンあたり0.06ドル、出力100万トークンあたり0.24ドルとして計算した。
入力料金：20,000 × 7 ÷ 1,000,000 × 0.06 ＝ 0.0084ドル
出力料金：20,000 × 61 ÷ 1,000,000 × 0.24 ＝ 0.2928ドル
推論料金の月額合計：約0.30ドル


- AI ツールを使った箇所と、自分で確かめた範囲：
基本、problem.mdを順に行うことで実施できたが、取り込んだファイルが足りなかったなどのエラー原因の整理とコマンド操作の支援を受けた。また、月額試算に関してもAIツールの支援を受けて計算した。
各コマンドの実行、Terraformのplan確認、AWSへのデプロイ、アプリの動作確認、ログの確認は自分で行った。

- 気づき・疑問：
AWSでは、アプリの動作だけでなく、認証・ログ・コスト管理まで含めた運用が必要だと分かった。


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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：Versions: 10 件を削除しました。
DeleteMarkers: 5 件を削除しました。
バケットを削除しました。
