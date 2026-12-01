**日本語** | [English](2026-amazon-ergo-model-release.md)

# Amazon Ergoのモデル仕様、Bedrockでの提供条件と評価

## 概要

- Amazon Ergo 1.0はソフトウェア開発向けのMoEモデル。総1.1兆パラメータ、トークン当たり550億が有効、コンテキストは100万トークン。
- Amazonによると、Bedrock通常モードは毎秒400超の出力トークン。さらに高速なTurboモードは限定プレビュー。
- 公開コーディング評価と、学習に含めなかったAmazon社内のFMR-Benchを掲載。提供条件はモデルカード、提供告知、重みのライセンスで確認した。

## 実務向け6行

- Amazonの報告ではDeepSWEはpass@1で74.2%、FrontierSWE v2はスコア31.5。評価ごとの指標と比較対象を確認する。
- FMR-BenchはAmazon内部の未学習課題。自身の開発タスクで結果がどこまで当てはまるかを確認できる。
- 発表時のBedrock通常料金は100万入力トークン当たり1米ドル、出力は3米ドル。再試行を含む完了タスク当たりの費用も見る。
- Turboの毎秒2,200出力トークンは限定プレビューの公称値で、料金は今後の発表とされた。
- データの処理場所に要件がある場合は、Bedrockの米国内とグローバルのクロスリージョン推論を確認する。
- 自己ホスト時は運用者が安全対策とデータ保護を担う。再配布やサービス提供では利用条件とモデル提供事業者向けの条項も確認する。

## 書誌・確認範囲

- Amazon Frontier Model Research、2026-12-01。2026-12-02 JSTに発表記事・Bedrockの提供告知・モデルカード・ライセンスを確認。独立ベンチマークや推論の実測は未実施。
- [Amazon Frontier Model Researchの発表](https://www.aboutamazon.com/amazon-ergo)
- [Bedrockモデルカード](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
- [Bedrockでの提供告知と対象リージョン](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)
- [Amazon Ergoの重みのライセンス](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html)

## 比較対象と提供条件

公開評価の表では外部の公開リーダーボードから引用した値に印がある。DeepSWEでは米国外の公開重みモデルにErgoより高い値がある。重みはAmazon独自ライセンスで、対象事業者の売上が条項の基準を上回る場合は別途契約が求められる。

## 関連ノート

[AWS re:Invent 2026のエージェント基盤](../llm-infrastructure/2026-aws-reinvent-agent-infrastructure.ja.md)

## 小規模な確認案

正否を確認できる通常の開発タスクで、エージェント構成と予算をそろえる。採用候補の推論環境について完了率、所要時間、モデル料金、再試行を記録する。
