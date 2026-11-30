**日本語** | [English](2026-google-agent-retrieval-searchdocuments.md)

# Google Agent Retrievalのマネージド取り込みと出典位置付き検索

## 概要

- Googleが、Agent Retrievalのマネージド取り込みと`SearchDocuments`を公開プレビューとして紹介した。
- Cloud Storage上のファイルを処理し、検索に合う断片を出典URIと文書のページ範囲、または動画の時刻付きで返す。
- APIが返すのは、後段で引用に使える検索結果。取り込み時間と応答時間はGoogleのサンプルでの計測。

## 実務向け6行

- マネージド取り込みは、対応ファイルの解析、分割、埋め込み生成、索引作成を担う。
- `SearchDocuments`は意味検索と全文検索を組み合わせ、合致する断片を返す。文章による回答の作成は後段が担う。
- 各断片には出典のURIとページ範囲、または動画の開始・終了時刻が付く。
- 文書検索にはフィルターと任意の再ランキングがある。記事によると動画用データストアは再ランキング非対応。
- Googleの例ではPDF18本の取り込みに約9分、合計約19分の動画に対する検索は1回0.3〜0.5秒だった。
- 試す場合は取り込み時間と検索時間を分けて測り、取得した箇所が引用内容を裏づけるか確認する。

## 書誌・確認範囲

- Yingxin Jiang、Kaz Sato、Google Developers Blog、2026-11-24。2026-12-01に公式API文書と照合。記事時点では公開プレビューのREST v1beta。実サービスでの再計測は未実施。
- [Google Developers Blog](https://developers.googleblog.com/from-files-to-cited-answers-in-one-api-call-managed-ingestion-and-searchdocuments-in-agent-retrieval/) · [SearchDocuments公式文書](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/vector-search-2/query-search/searchdocuments-api)

## 検索から引用まで

検索の前にファイルを取り込み、索引を作る。`SearchDocuments`は出典位置付きの断片を返す。回答文を作り、断片で裏づけられるかを確かめるのは後段の処理。記事はプレビューの対象を`us-east4`と`europe-west4`とし、裏側のCollectionには通常料金がかかると説明している。

## 関連ノート

[Raw RAGとエージェントのメモリ](2026-raw-rag-agentic-memory.ja.md)は、エージェントに原資料をどの粒度で渡すかの比較を扱う。

## 小規模な確認案

公開資料か模擬の検索結果を使い、質問への答えを含む箇所をシステムが引用するか確認する。利用が承認された試験では、取り込み時間と検索時間を別々に測る。活用状態は提案。
