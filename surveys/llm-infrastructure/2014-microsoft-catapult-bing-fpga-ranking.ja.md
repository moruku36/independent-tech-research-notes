**日本語** | [English](2014-microsoft-catapult-bing-fpga-ranking.md)

# Microsoft CatapultによるBingランキングのFPGA高速化

## 概要

- Qiitaの記事は、MicrosoftがBingの候補文書ランキング処理の一部をFPGAに移したProject Catapultの試験導入を解説する。
- 原論文では、サーバーごとのFPGAを接続し、特徴抽出・特徴量合成・圧縮・スコア計算を7基に分けた。8基目を予備として使う。
- 原論文のCPU版との比較では、同じp95遅延目標でランキング処理量がサーバー当たり95%増え、別の比較点では同じ投入負荷でp95遅延が29%短くなった。

## 実務向け6行

- 高速化したランキング段階と、前後の候補抽出や結果集約の境界を明記する。
- 部品単体の処理時間と、サービスの入力から出力までの処理時間を別々に測る。
- 同じp95目標で出せる処理量と、同じ負荷でのp95遅延をそれぞれ比較する。
- PCIe転送、FPGA間リンク、待ち行列、最も遅い段階を計測に含める。
- 処理結果を照合し、カードやリンクの障害時に予備への切り替えとソフトウェア経路を確認する。
- 装置費と電力に加え、回路・モデルの更新や障害対応にかかる運用コストを見積もる。

## 書誌・確認範囲

- Kazunori Sato、Qiita、2014-12-08公開、2015-01-22更新。Andrew Putnamほか、ISCA 2014。2026-12-05 JSTに記事と原論文の構成・評価・障害対応を照合。独立計測や現在のBing構成の確認は未実施。
- [Kazunori Sato氏のQiita記事](https://qiita.com/kazunori279/items/6f517648e8a408254a50)
- [Microsoft Researchの論文ページ](https://www.microsoft.com/en-us/research/publication/a-reconfigurable-fabric-for-accelerating-large-scale-datacenter-services/)
- [ISCA 2014原論文](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/Catapult_ISCA_2014.pdf)

## 資料の読み方

ISCA論文の試験基盤は1,632台で、そのうち672台がランキングサービスを実行した。95%は図15のp95目標を固定したときのスコアリング処理量。29%は図14の所定の投入負荷におけるp95スコアリング遅延の短縮。数値は当時のランキング実験のもので、Qiitaが記すユーザー向け本番展開は当時の予定。

候補スコアリングのように入出力が定義できる処理を一段選ぶ。CPU版とアクセラレーター版で出力の一致を確認し、同じ負荷でp95を測る。p95目標を固定した処理量と、予備への切り替え時の挙動も記録する。

## 関連ノート

[NVIDIAのメモリとシステムの協調設計](2026-nvidia-memory-full-stack-codesign.ja.md)
