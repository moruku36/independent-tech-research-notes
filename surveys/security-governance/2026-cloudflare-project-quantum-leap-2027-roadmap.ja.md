**日本語** | [English](2026-cloudflare-project-quantum-leap-2027-roadmap.md)

# CloudflareのProject Quantum Leapと2027年の移行計画

## 概要

- Cloudflareは製品と内部基盤の耐量子化目標を2029年から2027年に前倒しした。
- 発表時点でCloudflareへのブラウザー由来の接続の73%が耐量子暗号化を使うと報告。これらの接続の相手認証には従来の証明書が使われている。
- 2027年第1四半期にMerkle Tree Certificates（MTC）の発行準備、第2四半期に耐量子JWTとTLS・SSHの暗号化・認証への対応を目指す。

## 実務向け6行

- 対応状況は製品と接続区間を明示して記録する。
- 鍵確立と、証明書や署名による認証を別々に確認する。
- ブラウザー側、オリジン側、Tunnelなどで交渉された方式を個別に確認する。
- MTC発行の準備状況に加え、クライアント側の対応と信頼設定も確認する。
- JWT、TLS、SSHでは移行済みの機能と今後の予定を表にする。
- 73%という値を使う際は、観測対象と発表時点の値であることを添える。

## 書誌・確認範囲

- Cloudflare、2026-12-03。2026-12-04 JSTに公式記事、計画表、製品別記述を確認。接続の暗号方式や証明書の実測は未実施。
- [CloudflareのProject Quantum Leap発表](https://blog.cloudflare.com/project-quantum-leap/)

## 結果・発表の読み方

計画では2026年中に内部CAなど主要な構成要素を対応させ、2027年中に製品と内部基盤の移行を完了する。Cloudflareはオリジン向けに耐量子暗号化とプライベートCAでの認証対応を案内する。利用する構成ごとに実際の適用範囲を確認する必要がある。

## 関連ノート

[Cloudflare Radarの耐量子TLS指標が測る範囲](2026-cloudflare-radar-post-quantum-tls.ja.md)
