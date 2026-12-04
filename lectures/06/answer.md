# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': '"Versioning" "Amazon S3" what is versioning'})
- 気づき・疑問：
  - サーバーを1つずつ追加する意味とトークン消費の増加 最初は app/mcp_servers.json に3つのサーバーを一気に書いても動くのではないかと思ったが、1つずつ追加して試したことで、ツールが増えるにつれて入力トークン数が大きく増えること（STEP 2：715 tokens → STEP 3：2,230 tokens → STEP 4：11,249 tokens）に気づいた。特に AWS のツールは説明文が非常に長く、接続するだけで毎回のコンテキストを大きく消費するため、必要なサーバー・ツールだけに絞ることや、1つずつ動作確認しながら足すことの重要性を実感した。
  - 渡しているツールによってモデルの行動が変わること aws サーバーを追加する前に AWS のドキュメントについて質問したところ、モデルが既存の fetch_fetch を使って AWS 公式ページを直接読みに行って回答した。一方で aws サーバーを追加したあとに同じ質問をすると、専用の aws_aws___search_documentation を選んで検索し、必要に応じて検索語を日本語から英語に変えて再検索していた。エージェントのコードを変えなくても、どのツールを渡すかでモデルの動き方が大きく変わる点が興味深かった。
## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
