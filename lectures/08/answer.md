# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：
    - STEP 1 合格
    - STEP 2 不合格
    - STEP 3 合格
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：    
検索では出典根拠ページがあるため、不合格の原因は根拠ページを表示する指示をエージェントから消してしまったため
- 気づき・疑問：    
今回はMLflowのrunとTraceで不合格の原因を確かめたのですが、原因究明も自動化できないものでしょうか。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：     
`app/gate.py`において、次のように変更することで、`check_answer`に、回答内の引用ページをすべて取り出し、`retrieved`に含まれるか判定する`cited_pages_retrieved`を追加しました。`CHECK_NAMES`に表示名「出典のページ」も追加しています。
```python
# 回答の中の出典「第N回・PDF p.N」。同じ出典内の複数ページ表記にも対応する
CITATION = re.compile(
    r"第\s*(\d+)\s*回\s*[・･、,]?\s*PDF\s*p\.?\s*(\d+(?:\s*[,、]\s*p\.?\s*\d+)*)"
)
CHECK_NAMES = {
    "citation": "出典",
    "searched": "検索",
    "no_search_error": "検索エラーなし",
    "expected_lecture": "根拠の回",
    "cited_pages_retrieved": "出典のページ",
}
```
```python
def check_answer(answer: str, called: list[str], search_errors: list[str], expect_lecture: int,
                 retrieved: set[tuple[int, int]]) -> dict:
    """ルールで判定する。どれも LLM を呼ばずに決まる。

    retrieved は、検索で取得したページの (回, ページ) の集まり。例: {(2, 51), (2, 52)}
    """
    citations = CITATION.findall(answer)
    cited = {int(lecture) for lecture, _ in citations}
    cited_pages = {
        (int(lecture), int(page))
        for lecture, pages in citations
        for page in re.findall(r"\d+", pages)
    }
    return {
        "citation": bool(cited),
        "searched": "search_materials" in called,
        "no_search_error": not search_errors,
        "expected_lecture": expect_lecture in cited,
        "cited_pages_retrieved": bool(cited_pages) and cited_pages <= retrieved,
    }
```
- 結果：    
手順4では
```bash
uv run python -c "from app.gate import check_answer; print(check_answer('固定します（第2回・PDF p.52）', ['search_materials'], [], 2, {(2, 52)}))"
```
の実行結果は`True`です。
```text
{'citation': True, 'searched': True, 'no_search_error': True, 'expected_lecture': True, 'cited_pages_retrieved': True}
```
```bash
uv run python -c "from app.gate import check_answer; print(check_answer('固定します（第2回・PDF p.99）', ['search_materials'], [], 2, {(2, 52)}))"
```
の実行結果は`False`です。
```text
{'citation': True, 'searched': True, 'no_search_error': True, 'expected_lecture': True, 'cited_pages_retrieved': False}
```
次に手順4では
```bash
uv run --with mlflow==3.18.0 python -m app.gate --name ルールを追加
```
の実行結果は、MLflowの`Traces`の中の`Outputs`では次のとおりです。
```text
第3回講義資料では、エージェントのループの仕組みとして、モデルを動かすプログラムである「ハーネス」を介して、ツールの結果を自動的にモデルに入力し続ける仕組みであると説明されています。
具体的には、以下の手順でループが回るとされています：
    1. モデルが次の操作（呼び出し）を書く（第3回・PDF p.12）
    2. ツール（テスト・ファイル・検索など）を実行する（第3回・PDF p.12）
    3. その結果をコンテキストに戻す（第3回・PDF p.12）
また、エージェントはこのツールの結果を用いてループを回していくため、ステップ数が重なると誤差が累積する特性があるとされています（第3回・PDF p.19）。
```
- 気づき・疑問：Copilotにコーディングしてもらったからできたのですが、コードエ－ジェントの助けがないとできなかったと思っています。