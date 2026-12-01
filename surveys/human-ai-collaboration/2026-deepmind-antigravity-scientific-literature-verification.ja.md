**日本語** | [English](2026-deepmind-antigravity-scientific-literature-verification.md)

# Google Antigravityによる研究データ整理と引用検証

## 概要

- Google DeepMindが、論文の取得、データ抽出、引用監査を人と進めるAntigravityのツールを発表した。
- Dataset Curatorは抽出値を出典箇所に結びつける。Citation Checkerは参考文献の書誌確認と、引用先による主張の裏づけを別々に調べる。
- 指標は評価セットやモデルによって異なる。出典を確認できる一方、見逃しや判定保留は残る。

## 実務向け6行

- Dataset Curatorでは、研究者とエージェントが項目を定義し、本文や補足資料から構造化データを抽出する。
- ビューアーから抽出値の出典箇所を開き、前後の文脈を人が確認できる。
- 12種類・1,036論文の専門家作成ベンチマークで、平均F1はGemini 4 Carbonが0.65、Neonが0.63だった。
- 報告されたAPI費用は、それぞれ1論文あたり約1.05米ドルと0.38米ドル。ハーネスの料金は含まれない。
- 問題のある参考文献を検出する評価は17論文の969件で、Gemini 4 Argonの適合率90.2%、再現率70.1%だった。
- 引用先が主張を支えるかを判定する別の課題では、Gemini 4 Carbonの適合率95.1%、再現率76.2%、正解率86.0%だった。

## 書誌・確認範囲

- Anoushka Mazumdar、Lindsay Willmore、Taylan Cemgil、Johannes Welbl、Google DeepMind、2026-12-01。2026-12-02に発表と評価結果を確認。ツールの実行と独立再現は未実施。
- [Google DeepMindの発表](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)

## 何を測ったか

データ整理の評価では、専門家が整理した項目と抽出結果をプログラムで比較した。書誌確認では、問題が指摘された論文と公刊済みの対照を用いた。主張の評価は、引用による裏づけを調べる対象の特定と、根拠が実際に支えるかの判定に分かれる。料金は公表API単価に基づき、該当する推論・キャッシュ料金を含む。

## 人による確認

位置情報があると、抽出値と出典の文脈を確認しやすい。全文が得られない場合や根拠が足りない場合は判定保留になりうる。再現率を踏まえ、見逃した箇所がないかは人の確認が必要。

## 関連ノート

[PROVEの証拠に基づく相互レビュー](../agent-safety/2026-prove-evidence-grounded-peer-verification.ja.md)も、確認可能な根拠をレビューの評価に含める。

## 小規模な確認案

公開された森林研究の論文を数本選び、表の正解値と引用の不一致例を用意する。抽出漏れ、書誌の照合、主張の裏づけを別々に採点し、判定に使った出典箇所を残す。活用状態は提案。
