**日本語** | [English](2026-gke-self-service-5000-node-scaling.md)

# GKEの5,000ノードまでのセルフサービス拡張

## 概要

- Google Cloudは、条件を満たすGKEクラスタをサポートへの申請なしで5,000ノードまで拡張できると発表した。
- 公式文書では、1,000〜5,000ノードはリージョナルStandardまたはAutopilotが対象で、GKE Dataplane V2とPrivate Service Connectが必要。
- Googleは5分未満で拡張できると説明する。制御プレーンの直近8日間の規模履歴、Pod処理の高スループット設定、オートスケーラーの改善を挙げた。

## 実務向け6行

- クラスタのモード、リージョナル構成、Dataplane V2、Private Service Connectを確認する。
- 5,000ノードを超える場合は対象構成と割り当て増加の手続きを公式文書で確認する。
- 必要なCompute Engineの割り当て、ゾーンの容量、Pod用IPアドレスを事前に見積もる。
- スケール要求からノードReadyまでと、Podやジョブが実際に使えるまでを別々に計測する。
- 1,000ノードを超えたときの高スループット設定と、繰り返すバースト時の制御プレーンの状態を確認する。
- Pod間のアンチアフィニティがスケジューラーとクラスタオートスケーラーに与える影響を試す。

## 書誌・確認範囲

- Bo Fu、Piotr Betkier、Google Cloud Blog、2026-12-03。2026-12-05 JSTに公式記事と大規模クラスタのドキュメントを確認。実機でのスケール試験は未実施。
- [Google Cloudの発表](https://cloud.google.com/blog/products/containers-kubernetes/fast-self-service-gke-scaling-to-5000-nodes)
- [大規模GKEクラスタの要件](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/planning-large-clusters)

## 資料の読み方

Googleの5分未満という説明はノードのスケールに関する値。記事に再現に必要な全条件やばらつきは示されていない。ノードの割り当てとは別に、Podの配置、ボリュームのマウント、バッチの開始までを実際の構成で測る。

## 関連ノート

[GKEの動的スライス](2026-google-gke-dynamic-slicing.ja.md)
