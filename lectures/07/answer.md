# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text

```

- STEP 4 の apply の最後の行：
website_bucket_name = "simplechat-web-5299dd0f3d90eda02179ae4f07"
- STEP 4 の `cloudfront_distribution_id`：
cloudfront_distribution_id = "E162I87IJ1BH6T"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T16:46:09.070Z
INIT_START Runtime Version: python:3.14.mainline.v118 Runtime Version ARN: arn:aws:lambda:us-east-1::runtime:eaebdc1115476ede1dce9876df554dcaaae527c20c43bd19bfeaa754e9eafb4d
2026-12-06T16:46:09.502Z
START RequestId: 03235623-c033-47f7-ad60-9f3f0f4f81cf Version: $LATEST
2026-12-06T16:46:11.429Z
Initialized Bedrock client in region: us-east-1
2026-12-06T16:46:11.429Z
Processing message: こんにちは
2026-12-06T16:46:11.429Z
Using model: us.amazon.nova-lite-v1:0
2026-12-06T16:46:11.429Z
Calling Bedrock invoke_model API with payload: {"messages": [{"role": "user", "content": [{"text": "こんにちは"}]}], "inferenceConfig": {"maxTokens": 512, "stopSequences": [], "temperature": 0.7, "topP": 0.9}}
2026-12-06T16:46:12.162Z
Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問があれば遠慮なく聞いてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 25, "totalTokens": 27, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T16:46:12.170Z
END RequestId: 03235623-c033-47f7-ad60-9f3f0f4f81cf
2026-12-06T16:46:12.171Z
REPORT RequestId: 03235623-c033-47f7-ad60-9f3f0f4f81cf Duration: 2667.53 ms Billed Duration: 3096 ms Memory Size: 128 MB Max Memory Used
```

- 気づき・疑問：
terminalの出力が消えてしまって、step3の出力結果を張れなかったです。すみません。
problem.mdと授業動画でchatアプリをAWS上に作れたけど、中身は何を行っているのかもっと理解をしたいと思う。
ターミナルでコードを打つだけでアプリを開発できることに驚いた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
| 動作 | ログで確かめたこと（時刻、使ったモデル、トークン数、実行時間） |
時刻：2026-12-06T16:46:11
使ったモデル：us.amazon.nova-lite-v1:0
トークン数："inputTokens": 2,
        "outputTokens": 25,
        "totalTokens": 27,
実行時間：Duration: 2667.53 ms	Billed Duration: 3096 ms
| 公開範囲 | 画面の URL・API・サインアップを、誰が使えるか。ログインしないと何ができないか |
terraform.tfvarsで設定した、メールアドレスじゃないとチャット送信ができなかったり、APIを直接呼んでもエラーになる。
| 構成 | 「演習で作るアプリ」の表の役割が、どのリソースにあたるか（`terraform state list` で一覧を表示できます） |
画面配信：aws_cloudfront_distribution.website
画面ファイル保存：aws_s3_bucket.website
ユーザー認証：aws_cognito_user_pool.chatbot
APIの入口・認証：aws_api_gateway_rest_api.chatbot
                       aws_api_gateway_authorizer.cognito
アプリ処理：aws_lambda_function.chat
回答生成：aws_iam_role_policy.chat_lambda_bedrock
ログ：aws_cloudwatch_log_group.chat_lambda
| 月額試算 | 下の手順で計算した、推論の月額と、その前提 |
1. 1 か月の質問数：利用者 50 人 × 1 日 10 回 × 20 日 = 10,000 回
2. 1 回あたりの入力・出力のトークン数：平均150/300
3. 使ったモデル（`terraform output model_id`）の入力・出力の単価：
Amazon Nova 2 Lite	input USD 0.30  output USD 2.50
4. 推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）で計算します
             = 10,000×（150×0.3+300×2.5）=7950000
- AI ツールを使った箇所と、自分で確かめた範囲：
構成のとこを書くのにQuriのAIに手助けしてもらった。
- 気づき・疑問：
推論の月額が高すぎるので、おそらく入力出力トークンが大きすぎる。実際のアプリの本音の値段を知りたい。
RAGとかでトークン数を抑えたりとかをする理由が現実味を帯びてきた。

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
