# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
  - 直接登録方式：`search_materials`
  - MCP方式：`glossary_search_glossary`

- STEP 2 の [tool call]：
  ```
  [tool call]   glossary_search_glossary({'query': '3レベル'})
  ```

- STEP 3 の [tool call]：
  ```
  [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  ```

- STEP 4 の [tool call]：
  ```
  [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング とは'})
  [tool call]   aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets', 'topics': ['general']})
  ```

- 気づき・疑問：
  - エージェント本体のコードを変更せず、MCPの設定ファイルを変更するだけで、利用可能なツールを増やすことができた。
  - ローカルのMCPサーバーと外部で稼働するMCPサーバーを、共通の仕組みで利用できることを確認した。
  - 日本語による検索に続いて英語の検索語で再検索する挙動が確認できた。エージェントが検索結果に応じて追加のツール呼び出しを行う点が賢いなと感じた。
  - 今回はCodespacesではなく、Windowsのローカル環境で演習を実施した。APIキーはWindows DPAPIで暗号化して保存し、PowerShell起動時に講義用環境で読み込む仕組みを構築した。


## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - `app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加し、既存の講義概要取得関数をMCPツールとして公開した。
  - エージェント本体やMCPの接続設定は変更せず、ツール一覧の取得、講義概要の取得、全自動テストを実施した。

- 結果：
  - 利用可能なツールが7個から8個に増え、`glossary_get_lecture_summary` が追加された。
  - 「第2回では何を学びますか？」という質問に対して、新たに追加したツールが選択され、ファインチューニングとLoRAに関する講義概要が回答された。

  ```
  [tool call]   glossary_get_lecture_summary({'lecture': 2})
  ```

  - 全自動テスト：21 passed, 2 warnings in 5.21s

- 気づき・疑問：
  - サーバー側のコードを1行追加するだけで、エージェント側を変更せずに新しい機能を利用できることを確認した。
  - Python関数のdocstringや型ヒントが、モデルによるツール選択や引数の指定に利用される点が興味深かった。
  - 適切なツールを用意することに加えて、モデルが正しくツールを選択できるように、ツールの説明や引数を設計することも重要だと感じた。