**日本語** | [English](2026-raschka-open-weight-progress-index-lag.md)

# Progress Index v1で測る公開重みモデルの到達時期の差

## 概要

- 公開重みモデルのスコアに、一般利用可能なクローズドモデルが初めて到達した日をProgress Index v1で調べ、基準日との差を測った。
- Kimi K3.1 Proは337点。重み公開日の11月4日時点では64日差で、12月3日の観測時点では93日差だった。
- 同じ観測日に米国の公開重みモデルで首位とされたAmazon Ergoは323点で177日差。重み公開日の12月1日時点では175日差だった。

## 実務向け6行

- モデルの重みが公開された日と、比較を行った日を記録する。
- API提供日を重みの公開日と区別する。
- 比較に使った指数の版、スコア、推論設定をそろえる。
- 同じモデルでも基準日が後になると日数差は伸びるため、グラフと表の基準日を確認する。
- 指数に収録された一般利用可能なモデルを比較対象として扱う。
- 用途を選ぶ際は、総合指数に加えて必要なタスクの品質・費用・速度を測る。

## 書誌・確認範囲

- Sebastian Raschka、2026-12-03の分析。2026-12-05 JSTに記事の集計ルールとArtificial Analysisの指数説明を確認。モデルを再評価せず、指数が示す日差以外の能力差は推定していない。
- [Sebastian Raschkaの分析](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html)
- [Artificial Analysis Progress Index v1の説明](https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index)

## 資料の読み方

Progress Index v1は過去と現在の評価結果を項目反応理論で同一尺度に載せる。版によって評価項目が変わるIntelligence Indexの点数を、そのまま時系列で比べる方法とは異なる。記事の93日は12月3日を基準にした値で、11月4日の64日に経過した29日を加えたもの。非公開モデルの到達時期は観測対象に含まれない。

## 関連ノート

[Amazon Ergoのモデル仕様、Bedrockでの提供条件と評価](2026-amazon-ergo-model-release.ja.md)
