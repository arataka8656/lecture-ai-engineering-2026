# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[search_glossary] 
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：提供されているmcpサーバはどうやって探せばよいのだろうか。安全なmcpサーバだけを集めたサイトはあるのだろうか。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：用語集があるmcpサーバに、「get_lecture_summary」というツールを追加した後,lec02で何を学ぶかと質問した。
- 結果：tool callでlossary_get_lecture_summaryが呼び出され、正しく回答させることができた。
- 気づき・疑問：mcpサーバ側にあらかじめツールとして登録しておくと、エージェントはプロンプトの内容に応じて必要なツールを選択して回答することができた。仮に多くの似通ったツールを登録していた場合、エージェントはそれらツール群から最適なツールを選択するのだろうか、という疑問が浮かんできた。あまり多くのツールを与えすぎると、かえって混乱し、回答の精度が落ちるのかもしれないという仮説を立てた。
