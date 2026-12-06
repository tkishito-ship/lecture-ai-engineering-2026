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
      + source_code_hash               = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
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

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E3IZB7G1BCOE3X


- STEP 5 のログイン前の API の結果（curl の 1 行目）：HTTP status: 401（PowerShellのInvoke-WebRequestを使用。Response: {"message":"Unauthorized"}）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T08:50:33.649000+00:00 2026/12/06/[$LATEST]8b85181650aa4969a3b4a8ba7be655f1 Using model: us.amazon.nova-lite-v1:0
2026-12-06T08:50:34.604000+00:00 2026/12/06/[$LATEST]8b85181650aa4969a3b4a8ba7be655f1 Bedrock response: {"output": {"message": {"content": [{"text": "Terraformは、インフラストラクチャをコードとして管理・展開するためのツールで、クラウドサービスやネットワーク機器を自動化し、一貫性のある環境を構築します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 12, "outputTokens": 42, "totalTokens": 54, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T08:50:34.610000+00:00 2026/12/06/[$LATEST]8b85181650aa4969a3b4a8ba7be655f1 REPORT RequestId: 07498abb-89bb-4dcb-a97f-3163ad7ecbcb	Duration: 2899.34 ms	Billed Duration: 3275 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 375.56 ms
```

- 気づき・疑問：
  - クラウドのマネージドサービスを組み合わせることで、機能を一から実装することなく、AIアプリケーションを構築できること。
  - サーバーレスアーキテクチャによるインフラの管理・運用負荷の軽減と、利用規模に応じたスケーリング。
  - IaCによるインフラ構成のコード化、構築の自動化、再現性の向上、およびplanによる意図しない変更の防止。
  - CognitoやIAMなどの既存サービスを活用した認証・アクセス制御によるセキュリティ管理の効率化。
  - クラウド利用による開発・運用効率の向上と、従量課金、コールドスタート、特定のクラウドサービスへの依存などのトレードオフへの認識。
  - Windows・VS Code・PowerShellによるローカル開発環境の構築を通じた、環境の差異への対応とトラブルシューティングの重要性。
  - 利用者数やリクエスト数が増加した場合のスケーリング、最適なインフラ構成の設計方法。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装

- やったこと：
  - Amazon Bedrockの公式料金に基づく月額推論費用の試算。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  **動作**
  - 使用モデル：Amazon Nova Lite（`us.amazon.nova-lite-v1:0`）
  - 質問：Terraformとは何ですか？3行以内で説明してください。
  - 質問に対する正常な回答生成を確認。
  - ログ取得時刻：2026年12月6日 08:50 UTC。
  - 入力トークン数：12
  - 出力トークン数：42
  - 合計トークン数：54
  - Lambda実行時間：2,899.34 ms
  - Lambda課金対象時間：3,275 ms
  - Lambda初期化時間：375.56 ms
  - Lambda最大メモリ使用量：90 MB／128 MB

  **公開範囲**
  **公開範囲**
  - 画面のURLはインターネットからアクセス可能だが、他者には共有していない。
  - 現在の利用者は自身のみ。
  - Cognitoによる認証により、`allowed_emails` に登録されたユーザーのみチャットを利用可能。
  - 未認証でのAPI呼び出しはHTTP 401で拒否されることを確認。
  - ログインしなければ質問の送信やLLMによる回答生成は不可。


  **構成**

  | AWSサービス | 役割 |
  |---|---|
  | CloudFront | フロントエンドの配信 |
  | S3 | フロントエンドの静的ファイルの保存 |
  | Cognito | ユーザー管理・認証 |
  | API Gateway | APIの公開・認証・リクエストの中継 |
  | Lambda | アプリケーション処理・モデルの呼び出し |
  | Bedrock | LLMによる回答生成 |
  | CloudWatch Logs | 実行ログの記録・監視 |
  | IAM | AWSサービス間のアクセス権限制御 |

  Terraform stateの確認結果：
  - 管理対象リソース：36件
  - データソース：8件
  - 合計：44件

  **月額試算**

  利用条件の仮定：
  - 利用者数：100人
  - 1人あたりの質問数：10回／日
  - 月間稼働日数：20日
  - 月間質問数：100 × 10 × 20 = 20,000回

  Amazon Nova Liteの料金：
  - 入力：0.06 USD／100万トークン
  - 出力：0.24 USD／100万トークン
  - リージョン：米国東部（バージニア北部）
  - 料金区分：Standard Tier

  月額推論費用の計算：
  - 入力：20,000 × 12 × 0.06 ÷ 1,000,000 = 0.0144 USD
  - 出力：20,000 × 42 × 0.24 ÷ 1,000,000 = 0.2016 USD
  - 合計：0.216 USD／月

  出典：[Amazon Bedrock公式料金ページ](https://aws.amazon.com/jp/bedrock/pricing/)
  （2026年12月6日確認）

  1回の質問における実測トークン数に基づく試算。
  Bedrock以外のAWSサービスの料金、税金、無料枠は考慮していない。

- AI ツールを使った箇所と、自分で確かめた範囲：
  - ChatGPTを利用した環境構築手順の整理、コマンドの作成、エラーの原因分析、AWSリソースの構成整理、月額費用の計算、解答の作成支援。
  - Terraformのplan・apply、チャットの動作、未認証アクセス、CloudWatch Logs、Terraform state、AWS公式料金表については自身で確認。
  - AIの提案について、実行結果や公式情報との整合性を確認しながら作業を実施。

- 気づき・疑問：
  - 入力と出力で異なるトークン単価による推論費用の構造。
  - モデルの選択、質問数、会話履歴の長さによる推論費用の変化。
  - 短い質問1件の実測値を用いた月額費用試算の限界。



### 実装 の記録

<!-- 実装まで進んだら書きます。 -->


- 変更したところと理由：
  - 変更対象：`simplechat/terraform/terraform.tfvars`
  - 変更項目：`model_id`
  - 変更前：`us.amazon.nova-lite-v1:0`
  - 変更後：`us.amazon.nova-micro-v1:0`
  - 理由：推論単価の低いモデルへの変更による、
    回答品質、処理時間、推論費用への影響の検証。
  - 事前に推論プロファイルが `ACTIVE` であることを確認。

- plan の差分（最後の行と、変わるリソース）：
  - `aws_lambda_function.chat` のインプレース更新。
  - 環境変数 `MODEL_ID` のみ変更。
  - IAM権限の変更なし。
  - 新規リソースの作成、削除、置き換えなし。
  - `Plan: 0 to add, 1 to change, 0 to destroy.`
  - `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
  - Lambdaの設定更新時間：7秒。

- 変更の前後の結果（同じ質問での違い）：

  **評価条件**

  - 質問：Terraformとは何ですか？3行以内で説明してください。
  - 会話履歴：毎回リセット。
  - `maxTokens`：512
  - `temperature`：0.7
  - `topP`：0.9
  - 各モデル5回実行し、初回をウォームアップとして除外。
  - 評価対象：各モデル4回。

  **実測結果**

  | 評価項目 | Nova Lite | Nova Micro |
  |---|---:|---:|
  | 正常回答数 | 4/4 | 4/4 |
  | 平均入力トークン数 | 12 | 12 |
  | 平均出力トークン数 | 41.75 | 56 |
  | 平均合計トークン数 | 53.75 | 68 |
  | 平均Lambda実行時間（ms） | 602.33 | 586.23 |
  | 最小実行時間（ms） | 429.11 | 552.67 |
  | 最大実行時間（ms） | 770.22 | 610.54 |
  | 最大メモリ使用量（MB） | 90 | 90 |
  | 平均推論費用（USD／回） | 0.00001074 | 0.00000826 |
  | 月額推論費用（USD／2万回） | 0.2148 | 0.1652 |

  **実行時間の内訳**

  | 試行 | Nova Lite（ms） | Nova Micro（ms） |
  |---|---:|---:|
  | ウォームアップ | 540.04 | 2,878.99 |
  | 評価1 | 567.53 | 604.95 |
  | 評価2 | 770.22 | 552.67 |
  | 評価3 | 642.44 | 576.74 |
  | 評価4 | 429.11 | 610.54 |

  **回答品質の比較**

  - 両モデルともTerraformの基本的な用途を概ね正しく説明。
  - Nova Liteの方が簡潔で自然な日本語の回答。
  - Nova Microでは一部に不自然な日本語表現や冗長な説明。
  - Nova MicroによるTerraformをオープンソースとする説明には、
    現行バージョンのライセンスとの不整合。

  **推論費用の比較**

  - Nova Microの入出力トークン単価はNova Liteより41.7%低い。
  - 一方、平均出力トークン数は34.1%増加。
  - 実測トークン数に基づく推論費用の削減率は23.1%。
  - 平均Lambda実行時間は2.7%短縮したが、
    試行数が少なく測定時刻も異なるため、性能差は断定できない。

  **評価上の留意点**

  - 単一の質問に対する少数回の比較であり、
    モデルの一般的な回答品質や性能を評価したものではない。
  - 費用はBedrockの推論費用のみの試算。
  - 共有Bedrockへの切り替えの有無は完全には確認できていない。

- 戻し方と、戻した結果：
  - `terraform.tfvars` の `model_id` を
    `us.amazon.nova-lite-v1:0` に戻す。
  - Terraform planによる変更差分の確認。
  - `Plan: 0 to add, 1 to change, 0 to destroy.`
  - Lambdaの環境変数 `MODEL_ID` のみ更新。
  - `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
  - `terraform output -raw model_id` による設定の復元確認。
  - SimpleChatで同一質問に対する正常な回答生成を確認。
  - Lambdaログによる使用モデルの確認。

  切り戻し後のログ（2026年12月6日 14:45 UTC）：

  - `Using model: us.amazon.nova-lite-v1:0`
  - 入力トークン数：12
  - 出力トークン数：46
  - Lambda実行時間：2,767.02 ms
  - Lambda初期化時間：348.09 ms
  - 最大メモリ使用量：90 MB
  - `stopReason: end_turn`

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

## 片付け

- 片付けの状況：済
- 実施内容：
  - terraform plan -destroy による削除対象36件の事前確認。
  - terraform destroy による36件のリソースの削除。
  - Terraform stateの残存リソースが0件であることの確認。
  - delete-state-bucket.shによるstate用S3バケットの削除。
    - Versions：15件
    - DeleteMarkers：8件
    - 終了コード：0
  - AWS CLIによるS3、CloudFront、Lambda、API Gateway、Cognito、CloudWatch Logsの対象リソースの削除確認。
  - backend.hclの削除確認。
  - ローカルのVS Code環境を使用したため、Codespacesの停止操作は対象外。