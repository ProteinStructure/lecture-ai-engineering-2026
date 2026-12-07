# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：
  `Plan: 36 to add, 0 to change, 0 to destroy.`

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
  `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`

- STEP 4 の `cloudfront_distribution_id`：
  `E2FSDQHV1XBIN4`

- STEP 5 のログイン前の API の結果（`curl` の1行目）：
  `HTTP/2 401`

- STEP 5 の Lambda のログ：

```text
2026-12-07T02:00:43.394000+00:00 2026/12/07/[$LATEST]eac2327bab874b3bb576a9354add6d6c Using model: us.amazon.nova-lite-v1:0
2026-12-07T02:00:45.253000+00:00 2026/12/07/[$LATEST]eac2327bab874b3bb576a9354add6d6c Bedrock response: {"output": {"message": {"content": [{"text": "タンパク質の立体構造解析は、タンパク質の三次元構造を決定するための技術です。タンパク質の機能は、その三次元構造に大きく依存しているため、立体構造解析はタンパク質の機能を理解する上で非常に重要です。\n\nタンパク質の立体構造解析を行う方法として、X線結晶解析、核磁気共鳴（NMR）分光法、クライオ電子顕微鏡（Cryo-EM）などがあります。\n\nX線結晶解析は、タンパク質の結晶を作り、X線を当てて回折パターンを分析することで、タンパク質の原子レベルの三次元構造を解明します。NMR分光法は、タンパク質を溶液中に置き、核磁気共鳴を利用してタンパク質の三次元構造を決定します。クライオ電子顕微鏡は、極低温下でタンパク質の電子顕微鏡像を撮影し、三次元構造を再構成します。\n\nこれらの技術は、タンパク質の構造生物学研究において重要な役割を果たしており、薬物の設計や疾患のメカニズムの解明などに活用されています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 16, "outputTokens": 284, "totalTokens": 300, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T02:00:45.274000+00:00 2026/12/07/[$LATEST]eac2327bab874b3bb576a9354add6d6c REPORT RequestId: b2b01d96-ec37-4005-b60c-4525156f63c1        Duration: 3673.51 ms    Billed Duration: 4008 ms        Memory Size: 128 MB     Max Memory Used: 90 MB      Init Duration: 334.35 ms
```

- 気づき・疑問：

Cognitoによる認証を経由してチャットアプリにログインし、Amazon Bedrockから回答を取得できることを確認した。また、認証情報を付けずにAPIを呼び出すとHTTP 401が返り、未認証のリクエストが拒否されることを確認した。CloudWatch Logsでは、使用モデルや入出力トークン数、Lambdaの実行時間を確認できた。


## 宿題

- どこまで進んだか：基礎

- やったこと：
  Terraformを用いてAmazon Bedrockを利用するチャットアプリをAWSにデプロイした。Cognitoによる認証、CloudFront経由での画面表示、Bedrockによる回答生成、未認証APIアクセスの拒否、CloudWatch Logsによる実行状況の確認を行った。また、Terraform state listを用いて構成リソースを確認した。

- 基礎の記録：

  **1. 動作**

  - 実行日：2026年12月7日
  - ログ上の実行時刻：11:00:43～11:00:45（日本時間）
  - 使用モデル：us.amazon.nova-lite-v1:0
  - 入力トークン数：16
  - 出力トークン数：284
  - 合計トークン数：300
  - Lambda実行時間：3673.51 ms
  - 課金対象実行時間：4008 ms
  - 最大メモリ使用量：90 MB（割り当て128 MB）

  CloudWatch Logsで、使用モデル、Bedrockの応答、入出力トークン数、Lambdaの実行時間を確認した。

  **2. 公開範囲**

  - 画面：Amazon CloudFront経由で配信される。画面自体は公開URLからアクセスできるが、チャットを利用するには認証が必要。
  - 利用者：terraform.tfvarsのallowed_emailsに指定したメールアドレスの利用者に限定される。
  - API：Amazon API Gatewayが入口となり、Cognitoの認証を通過したリクエストのみチャット処理を利用できる。
  - サインアップ：利用者自身による新規登録はできず、管理者が登録したユーザーのみログインできる。
  - 未認証アクセス：認証情報を付けずにAPIを呼び出したところ、HTTP/2 401が返り、アクセスが拒否された。
  - 画面のURLは課題の指示に従い記載しない。

  **3. 構成**

  - 画面の配信（CDN）：Amazon CloudFront
    - aws_cloudfront_distribution.website
    - aws_cloudfront_origin_access_control.website
  - 画面ファイルの保存：Amazon S3
    - aws_s3_bucket.website
    - aws_s3_object.config_js
    - aws_s3_object.frontend
    - aws_s3_object.index_html
    - aws_s3_bucket_policy.website
    - aws_s3_bucket_public_access_block.website
  - 利用者の認証：Amazon Cognito
    - aws_cognito_user_pool.chatbot
    - aws_cognito_user_pool_client.chatbot
    - aws_cognito_user.allowed[0]
  - APIの入口：Amazon API Gateway
    - aws_api_gateway_rest_api.chatbot
    - aws_api_gateway_authorizer.cognito
    - aws_api_gateway_resource.chat
    - aws_api_gateway_method.chat_post
    - aws_api_gateway_integration.chat_post
    - aws_api_gateway_deployment.chatbot
    - aws_api_gateway_stage.prod
  - アプリの処理：AWS Lambda
    - aws_lambda_function.chat
    - aws_iam_role.chat_lambda
    - aws_lambda_permission.api_gateway
  - 回答の生成：Amazon Bedrock（Amazon Nova Lite）
    - LambdaからBedrockを呼び出す構成。
    - MODEL_ID環境変数でモデルを指定し、aws_iam_role_policy.chat_lambda_bedrockで呼び出し権限を設定している。
    - Bedrock自体はTerraform state上の作成リソースではなく、Lambdaから利用するマネージドサービスである。
  - ログ：Amazon CloudWatch Logs
    - aws_cloudwatch_log_group.chat_lambda
  - Terraform state：Amazon S3
    - setup-state-bucket.shで作成した別のS3バケットに保存している。

  **4. 月額試算**

  利用者100人、1人あたり1日10回、月20日利用すると仮定する。

  月間質問数：
  100人 × 10回 × 20日 = 20,000回

  1回あたりのトークン数は、CloudWatch Logsで確認した実測値を使用する。
  - 入力：16トークン
  - 出力：284トークン

  使用モデル：us.amazon.nova-lite-v1:0
  リージョン：us-east-1
  Standardオンデマンド料金：
  - 入力：100万トークンあたり $0.06
  - 出力：100万トークンあたり $0.24

  入力料金：
  20,000 × 16 ÷ 1,000,000 × 0.06 = $0.0192

  出力料金：
  20,000 × 284 ÷ 1,000,000 × 0.24 = $1.3632

  推論料金の月額：
  $0.0192 + $1.3632 = $1.3824（約$1.38）

  この試算は、1回の質問あたりのトークン数が毎回同じと仮定した推論料金のみの概算である。会話履歴が長くなると入力トークン数も増加する。また、Lambda、API Gateway、CloudFront、S3、CloudWatch Logsなどの料金は含まない。無料利用枠を差し引く前の金額として計算した。

- AI ツールを使った箇所と、自分で確かめた範囲：

  ChatGPTを利用して、課題の手順確認、AWS・Terraformのコマンドの意味の理解、エラーや実行結果の確認、answer.mdの記録内容の整理を行った。実際のAWSログイン、Terraformの初期化・plan・apply、ブラウザでのログインとチャット動作確認、未認証APIアクセスの確認、CloudWatch Logsの取得、terraform state listの実行は自分で行い、結果を確認した。

- 気づき・疑問：

  AWS上にアプリをデプロイすることで、ローカル環境だけでなく公開URLから利用できることを確認した。また、Cognitoによる認証とAPI Gatewayの認証機能を組み合わせることで、未認証のアクセスを制限できることが分かった。CloudWatch Logsを利用すると、LLMの使用状況だけでなくLambdaの実行時間やメモリ使用量も確認できることが分かった。さらに、モデルのトークン単価と実測トークン数から、利用量に応じた推論料金を試算できた。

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
- state 用のバケットの削除：
  `バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
