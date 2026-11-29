# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]
- STEP 2 の [tool call]：
glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：
awsのような外部サーバーを接続することで簡単に早くツールを使えるようになるのはとても便利だと思った。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：app/mcp_server.pyにget_lecture_summaryツールを追加して、ツールがちゃんと増え、ツールを呼び出して質問に答えれるようにする。
- 結果：
mcp_server.pyにserver.tool()(tools.get_lecture_summary)を追加。--list-toolsで見えているか確認できた。
質問「第二回では何を学びますか」では四つのポイントに分けて正確に内容を出力できた。
- 気づき・疑問：
ツールを一個の関数にすること、それをMCPサーバーで管理することで、効率的な開発が行えるのだなと実感した。
MCPサーバーをなんなく使ってるけど、APIのようにお金はかからないのか知りたい。
