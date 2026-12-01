**日本語** | [English](2026-cloudflare-pqc-lattice-research-practical-security.md)

# 格子暗号研究を受けたCloudflareの耐量子暗号評価

## 概要

- Anthropicが公開した格子問題に関する4本の論文とLeanによる形式化を受け、Cloudflareが見解を示した。
- 必要な量子計算資源と実行時間を踏まえ、既存のML-KEMとML-DSAの実用パラメータに対する実行可能な解読には至っていないと評価する。
- 公開時点の研究に対する見解。方式の無条件の安全性や個別実装を検証したものではない。

## 実務向け6行

- Anthropicが格子問題の論文4本とLeanによる形式化を公開し、Cloudflareが運用中の暗号への影響を論じた。
- NISTのML-KEMは鍵カプセル化、ML-DSAはデジタル署名の標準。
- 入力規模が大きい場合の理論的な改善があっても、実用パラメータで必要な資源は依然として膨大になりうる。
- Cloudflareは膨大な量子メモリを要し、実用サイズでは既知の古典計算の手法より時間がかかると評価した。
- Cloudflareは移行を継続し、記事公開時点で同社への人間由来トラフィックの73%が耐量子暗号化されていると報告した。
- 73%の母集団はCloudflareへの人間由来トラフィック。個別実装、証明書署名、安全余裕の確認には別の根拠が要る。

## 書誌・確認範囲

- JP Aumasson、Mari Galicer、Christopher Patton、Bas Westerbaan、Cloudflare Blog、2026-12-01。2026-12-02に本文、Anthropicリポジトリの公開物の説明、NIST標準の概要を確認。計算資源の独立推定、Leanの証明チェック、実装試験は未実施。
- [Cloudflareの記事](https://blog.cloudflare.com/pq-is-still-safe) · [ML-KEMの標準 FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) · [ML-DSAの標準 FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)

## 評価の範囲

計算量の理論的な結果は、仮定と実用パラメータに対する見積もりを合わせて読む。Cloudflareは今回の研究が理論を進めたとしつつ、実用パラメータで現実的に実行できる解読は示されていないと述べる。これは公開時点の対象研究に対する評価。

## 関連ノート

[Cloudflare Radarの耐量子TLS指標](2026-cloudflare-radar-post-quantum-tls.ja.md)に、エッジで計測する鍵交換と、日次スキャンで調べるオリジン対応率の分母を記録している。

## 小規模な確認案

架空のソフトウェアの棚卸しで、用途ごとに暗号方式、標準、パラメータを整理する。研究結果を読む際は、結論が当てはまる具体的な設定と計算資源の仮定を記録する。活用状態は提案。
