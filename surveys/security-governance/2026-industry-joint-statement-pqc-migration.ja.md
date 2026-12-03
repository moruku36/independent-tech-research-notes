**日本語** | [English](2026-industry-joint-statement-pqc-migration.md)

# 8社の共同声明と耐量子暗号への移行

## 概要

- Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracleは、NISTの耐量子暗号標準への移行を急ぐよう促す米政府の指針を支持した。
- 声明は、各社が組織や政府の導入を支援していると説明する。個別製品の対応時期や移行の完了状況は記載していない。
- 米ONCD・NSA・CISAは別の声明で、最近のAIによる進歩が暗号に直ちに広範な脅威をもたらすとは現時点で評価していないとした。

## 実務向け6行

- TLS、VPN、証明書、コード署名など、自組織が使う公開鍵暗号と依存先を棚卸しする。
- NISTのFIPS 203（ML-KEM）は鍵確立用。FIPS 204（ML-DSA）と205（SLH-DSA）はデジタル署名用で、用途別に移行計画を作る。
- 長期に機密を保つデータや重要なシステムから優先度を決める。
- ベンダーの対応製品・バージョンを確認し、取引先やクライアントとの相互運用を試す。
- 署名や鍵確立を更新するときは、小規模な導入で交渉結果や互換性を確認し、展開の担当者と移行期限を記録する。
- 理論研究、公的機関の脅威評価、自社環境で得た互換性の証拠を区別して扱う。

## 書誌・確認範囲

- 8社の共同声明、OpenAI掲載、2026-12-02。2026-12-03 JSTに共同声明、米政府の別声明、英国NCSCの研究評価、NISTの移行指針・標準の告知を確認。実装検証は未実施。
- [8社の共同声明（OpenAI掲載）](https://openai.com/index/joint-statement-post-quantum-cryptography/)
- [米ONCD・NSA・CISAの共同声明（NSA掲載）](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/)
- [英国NCSCによる研究の評価](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research?adhoc_referrer=4180900817587)
- [NIST IR 8547の移行指針](https://www.nist.gov/publications/transition-post-quantum-cryptography-standards)
- [NISTのPQC標準の承認告知](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved)

## 関連する公的評価

米ONCD・NSA・CISAは進展を受けて官民での移行加速を求め、対象のアルゴリズムや技術結果を声明で特定していない。英国NCSCはAnthropicの公表研究を名指しで評価し、標準化・導入済みのML-KEMとML-DSAに対する脅威とは評価していない。両機関の声明は評価対象が異なる。

## 関連ノート

[格子暗号研究を受けたCloudflareの耐量子暗号評価](2026-cloudflare-pqc-lattice-research-practical-security.ja.md)

## 小規模な確認案

検証用の接続を一つ選び、現在の鍵確立方式と両端の対応バージョンを記録する。対応するテスト環境で交渉された方式、接続失敗、既存クライアントとの互換性を照合し、展開前に結果を確認する。
