**日本語** | [English](2026-minimax-m4-api-and-weights-release.md)

# MiniMax M4のAPI提供、重みの公開予定と推論基盤

## 概要

- MiniMax M4は総2.74兆パラメータ、トークン当たり660億が有効なMoE。公式API文書には100万トークンのコンテキストを掲載。
- APIで提供されており、確認時点の公式リポジトリでは重みは今後の公開とされていた。
- MiniMaxはAscend 950DTを使った測定を紹介し、VentureBeatはKVキャッシュとストレージの設計も報じた。

## 実務向け6行

- APIで利用できる時期と、重みを取得できる時期を別々に追う。
- 自己ホストを検討する際は、公開された重み・ライセンス・推論ランタイムを確認する。
- API料金は100万トークン当たり入力0.80米ドル、出力3.10米ドル、キャッシュ読み出し0.05米ドル。
- 価格比較では推論設定、再試行、キャッシュ率と完了タスク当たりの費用を記録する。
- アクセラレーター比較では、同時実行時の総スループットと利用者ごとの生成速度を分けて確認する。
- 公式の評価値を使う場合は、比較モデル、ハーネス、タスク条件を添える。

## 書誌・確認範囲

- Carl Franzen、VentureBeat、2026-12-03 PT。2026-12-04 JSTに共有記事とMiniMaxのリポジトリ・API文書・料金表を確認。API推論と自己ホストの実測は未実施。
- [VentureBeatの報道](https://venturebeat.com/technology/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come)
- [MiniMaxの公式リポジトリ](https://github.com/MiniMax-AI/MiniMax-M4)
- [MiniMaxのAPIモデル一覧](https://platform.minimax.io/docs/guides/models-intro)
- [MiniMaxの公式API料金](https://platform.minimax.io/docs/pricing/overview)

## 結果・発表の読み方

公式リポジトリはAscend 950DTでのスループット・遅延を他のモデルと比較している。モデルや実行条件が異なるため、記事の結果は各条件での測定として扱う。報道が挙げた旧版のライセンスはM4への適用を確認できない。

## 関連ノート

[Amazon Ergoのモデル仕様、Bedrockでの提供条件と評価](2026-amazon-ergo-model-release.ja.md)
