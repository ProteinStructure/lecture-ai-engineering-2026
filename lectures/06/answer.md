# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加し、講義要約を取得する関数をMCPツールとして公開した。
- 結果：`uv run python -m app.mcp_agent --list-tools` で `glossary_get_lecture_summary` が追加されたことを確認した。また、`--trace` を用いた質問で同ツールが実際に呼び出され、講義要約が返ることを確認した。`uv run pytest -q` では21件すべてのテストが成功した。
- 気づき・疑問：既存の関数をMCPツールとして公開することで、エージェントから講義内容を取得できることが分かった。
