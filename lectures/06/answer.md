# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary、glossary_get_lecture_summary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング'})
- 気づき・疑問：MCP サーバーごとにツール名へサーバー名が付くため、複数サーバーでもツールを区別できる。外部サーバーでは、ツールに渡した URL や検索語がサーバー提供者へ送られる点に注意が必要である。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加し、エージェント側の設定は変更せずにツール一覧と呼び出しを確認した。
- 結果：`glossary_get_lecture_summary` が一覧に表示され、`第2回では何を学びますか？` の質問で `glossary_get_lecture_summary({'lecture': 2})` が呼ばれた。`uv run pytest -q` は全24テストが通過した。
- 気づき・疑問：エージェントは起動時にサーバーへ公開ツール一覧を問い合わせるため、サーバー側へツールを追加するだけでエージェントから利用できる。ツールの説明文や引数の型ヒントは、MCP クライアントのモデルに渡る形に変換される。
