# 第7回 解答


## 演習


<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->


- STEP 3 の plan の最後の行： Plan: 36 to add, 0 to change, 0 to destroy.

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


- STEP 4 の apply の最後の行： Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`： EZRMPVGLKHMQT

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）： HTTP/2 401

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：


```text
2026-12-07T05:18:38.942000+00:00 2026/12/07/[$LATEST]47ab52127610422bb944a1f15b51093c Using model: us.amazon.nova-lite-v1:0
2026-12-07T05:18:39.723000+00:00 2026/12/07/[$LATEST]47ab52127610422bb944a1f15b51093c Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have any questions or need information on a particular topic, feel free to let me know. Whether it's about science, technology, history, or something else, I'm here to help."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 52, "totalTokens": 53, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T05:18:39.743000+00:00 2026/12/07/[$LATEST]47ab52127610422bb944a1f15b51093c REPORT RequestId: e5cf88f1-ad22-4797-9159-d5e8e8bbca7e    Duration: 2649.42 ms    Billed Duration: 2991 ms        Memory Size: 128 MB    Max Memory Used: 90 MB   Init Duration: 341.07 ms
```


- 気づき・疑問：
  - plan を先に読むことで、作成だけ（36 to add、destroy なし）であること、Lambda の実行環境（python3.14、timeout 30、MODEL_ID）が作られる前に確認できた。IAM ポリシーも、Bedrock の `InvokeModel` / `InvokeModelWithResponseStream` と共有ロールへの `sts:AssumeRole` に限られていることを確認した。
  - 画面の URL を手元のブラウザで開くと `DNS_PROBE_FINISHED_NXDOMAIN` になり、スマホでもサーバーが見つからなかった。一方で、ディストリビューションは Deployed で、Codespace から `curl -I` すると HTTP/2 200 が返り、Google の DNS（8.8.8.8）に聞くと名前解決できた。サイトや AWS 側ではなく、手元の DNS が新しい CloudFront のドメインをまだ引けていないことが原因と考えられるが、ブラウザのセキュア DNS や端末の DNS を Google に変えても今回は開けなかった。疑問として残った。
  - そのため STEP 5 の画面からのログイン確認はできなかった。代替として、ログインなしの API が 401 を返すこと（上の記録）、CloudFront が 200 を返すこと、Lambda を直接呼び出して（発展2で使う方法）回答が返ることと、そのログで確認した。招待メールは届いており、Cognito のユーザーが作られていることは確認できている。
  - Lambda の初回呼び出しでは REPORT に Init Duration（341.07 ms）が付き、Duration も 2649.42 ms と長めだった。コールドスタートの影響が見えた。


## 宿題


<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->


- どこまで進んだか：基礎

- やったこと：演習の初回デプロイ（STEP 1〜5）を完了し、plan の確認、apply、ログイン前の API の応答、Lambda のログを確認した。画面の URL は手元の DNS の問題でブラウザでは開けなかったため、CloudFront への `curl`（200）と Lambda の直接呼び出し（200、回答あり）で代替確認した。その後、片付けまで行った。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-07 14:18 JST（ログは UTC で 05:18）に、質問「Hello」を送り、回答が返った。ログで、使ったモデルが `us.amazon.nova-lite-v1:0`、usage が入力 1 トークン・出力 52 トークン（合計 53）、stopReason が `end_turn` であることを確認した。REPORT では Duration 2649.42 ms、Billed Duration 2991 ms、Memory Size 128 MB、Max Memory Used 90 MB、Init Duration 341.07 ms だった（初回のためコールドスタートを含む）。
  - 公開範囲：画面の URL は、URL を知っている人はログイン画面まで開ける（CloudFront から `curl` で 200 が返ることを確認）。ただしサインアップはできず（画面に Create Account のタブはなく、Cognito は管理者が作ったユーザーだけ）、ログインできるのは `allowed_emails` に書いた 1 つのアドレスだけである。API は、ログインせずに呼ぶと API Gateway の Cognito オーソライザーが 401 を返し、Lambda は呼ばれない（ログにも出ない）。画面ファイルの S3 バケットは一般公開がブロックされ、CloudFront の OAC 経由でのみ読める構成だった。
  - 構成：「演習で作るアプリ」の役割と、`terraform state list` で確認したリソースの対応は次のとおり。画面の配信（CDN）＝ `aws_cloudfront_distribution.website` と `aws_cloudfront_origin_access_control.website`。画面ファイルの保存 ＝ `aws_s3_bucket.website` ほか S3 関連と `aws_s3_object.index_html`、`aws_s3_object.frontend[...]`、`aws_s3_object.config_js`。利用者の認証 ＝ `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`。API の入口 ＝ `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_stage.prod` など。アプリの処理 ＝ `aws_lambda_function.chat`（関数名 `simplechat-chat`、実行ロール `aws_iam_role.chat_lambda`、Bedrock の権限 `aws_iam_role_policy.chat_lambda_bedrock`）。回答の生成 ＝ Lambda の環境変数 `MODEL_ID`（`us.amazon.nova-lite-v1:0`）で指定する Amazon Bedrock。ログ ＝ `aws_cloudwatch_log_group.chat_lambda`（保持 7 日）。このほかに、Terraform の state を保存する S3 バケットをスクリプトで 1 つ作った（state の一覧には出てこない）。
  - 月額試算：前提は problem.md の例どおり、利用者 100 人 × 1 日 10 回 × 20 日 ＝ 月 20,000 回の質問とする。1 回あたりのトークン数は上のログの usage（入力 1、出力 52）を使う。モデルの単価は Amazon Bedrock の料金ページで、Amazon Nova Lite（us-east-1）の入力 $0.06／100 万トークン、出力 $0.24／100 万トークンだった。推論の月額 ＝ 20,000 ×（1 × 0.06 ＋ 52 × 0.24）／1,000,000 ＝ 20,000 ×（0.06 ＋ 12.48）／1,000,000 ≒ $0.25／月。ただしこれは「Hello」への短い回答 1 回の usage をそのまま使った試算で、会話を続けると履歴が入力に含まれるため入力トークンは増える。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs にも利用量に応じた料金が別にかかり、上記は無料利用枠を引く前の金額である。

- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツール（Muse）を使った箇所：演習の手順の案内と出力の読み取り（plan の確認、ログからの数値の抽出）、月額試算の計算、`answer.md` の文章の組み立て。
  - 自分で確かめた範囲：AWS へのログインと実行先の確認、すべての Terraform / AWS CLI コマンドの実行（自分の Codespace 上）、plan の数字と Lambda のブロック、apply の結果と `cloudfront_distribution_id`、ログイン前の `curl` の結果、Lambda のログ、destroy と state バケット削除の結果は、いずれも自分の実行結果を見て確認した。アカウント ID・メールアドレス・パスワード・画面の URL は AI に渡していない（plan とログは伏せ字化したものを渡した）。

- 気づき・疑問：
  - 「Hello」のような短い質問では入力が 1 トークンしかなく、費用は出力トークン（52）がほぼ決めていた。回答が長くなる使い方では、試算より出力側の費用が膨らむと考えられる。
  - 月額試算は前提（質問数と 1 回のトークン数）で大きく変わるので、単価そのものより、ログの usage を実測して積み上げる手順が大事だと感じた。
  - CloudFront の URL が手元の DNS でだけ引けなかった件は、原因の切り分け（Deployed の確認、`curl` で 200、Google の DNS では解決）まではできたが、なぜ手元の環境で引けなかったかは分からなかった。



<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。

     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->


- 片付けの状況：済

- `terraform destroy` の最後の行： Destroy complete! Resources: 36 destroyed.

- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）： バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
