# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 Versioning overview', 'topics': ['general']})
- 気づき・疑問：設定ファイルに fetch サーバーの4行と AWS Knowledge サーバーの1行を足すだけで、エージェントが Web ページを取得したり、AWS のドキュメントを検索したりできるようになった。思っていたより簡単だった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` の 1 行を書き足した。`app/mcp_servers.json` と `app/mcp_agent.py` は変えずに、ツールの一覧を表示し、「第2回では何を学びますか？」と質問した。
- 結果：一覧のツールが 7 個から 8 個になり、`glossary_get_lecture_summary` が増えた。質問では `glossary_get_lecture_summary({'lecture': 2})` が呼ばれた。`uv run pytest -q` は 21 passed。
- 気づき・疑問：演習ではツールを使う側だったが、宿題では公開する側を試した。公開は1行で済み、関数に書いてある説明文（docstring）が、そのままツールの説明としてモデルに渡っていた。
