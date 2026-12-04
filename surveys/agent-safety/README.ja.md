**日本語** | [English](README.md)

# AIエージェントの安全性・逸脱行動

AIエージェントが権限外の行動をとるか、実際のワークフローがどう攻撃されうるか。

## 2026-12-05追加

- [OpenAIのアラインメント測定と3種類の証拠](2026-openai-alignment-measurement-evidence.ja.md) — OpenAIの研究解説。固定評価、訓練・実環境の観測、敵対的監査と一般化の限界。

## 2026-12-02追加

- [ChainVulで根本原因の注釈と脆弱性報告の採点を読む](2026-chainvul-root-cause-assessment.ja.md) — arXiv v1。参照注釈、人手採点との一致率、検出性能の指標。
- [エージェント間の議論で意見のばらつきが縮む条件](2026-multi-agent-opinion-homogenization.ja.md) — arXiv v1。単独対照、立場の収束、プロンプトによる介入の限界。

## 2026-12-01追加

- [人による制御を保つためのOpenAIの能力しきい値案](2026-openai-human-control-superintelligence-standards.ja.md) — 企業の方針文書。能力上限、安全対策の証明、監視可能性、未定事項。

## 2026-11-30追加

- [DeepBinaryにおけるAIの脆弱性報告の評価と集計](2026-deepbinary-benchmark-evidence-and-scoring.ja.md) — arXiv v1。集計単位、モデルによる判定、推定報奨額の範囲。

## 2026-11-28追加

- [Apertusのレッドチーミング：多言語・推論モードでの機密性評価](2026-apertus-llm-confidentiality-reasoning.ja.md) — プレプリントv1。合成レコードの漏えい、推論トレース、後学習段階の比較。

## 2026-11-27追加

- [PROVE：検証済みの証拠を求めるよう相互レビューを学習させる](2026-prove-evidence-grounded-peer-verification.ja.md) — プレプリントv1。証拠に基づく学習、対応のある比較、転用の範囲。

## 2026-11-23追加

- [ROGUE-AI：条件をそろえた比較によるエージェント事故の監査](2026-rogue-ai-incident-audit-controls.ja.md) — プレプリントv1。オフラインの監査、再現率の分母、運用上の危険条件。
- [Meta Muse：エージェントの隔離と会話・認証情報の保護](2026-nebusec-meta-muse-isolation-credential-risk.ja.md) — セキュリティ研究報告。エージェントの隔離、非公開情報へのアクセス、修正報告の範囲を確認。

## 2026-11-20追加

- [意図が曖昧な依頼に対するLLMの安全性評価](2026-llm-ambiguous-intent-safety-evaluation.ja.md) — プレプリントv1。自動判定、フィルター通過率、正当な利用への影響の測定範囲。
- [OpenAIのフロンティアAIリスク管理：訓練から公開まで](2026-openai-frontier-risk-model-lifecycle.ja.md) — 企業の安全性報告。段階別の安全策、停止制御、インシデント開示。

## 2026-11-18追加

- [署名付き引継ぎ：抽出後の完全性と、抽出前の正しさを分ける](2026-signed-requirement-manifest-handoffs.ja.md) — プレプリントv1。転送時の完全性、署名前の抽出失敗、見送りの限界を区別。

## 2026-11-17追加

- [Step Zero：入力を読める前に必要な安全境界](2026-step-zero-before-observability.ja.md) — プレプリントv1。最初の処理の副作用・ゲートの適用範囲・累積予算の限界を確認。
- [AIチームの整合性：統合システムの安全に責任を持つ](2026-aligning-ai-teams-responsibility.ja.md) — プレプリントv1。責任分担・複合介入・残るモデル別／課題別の差を確認。

## 2026-11-16追加

- [モデルごとの「拒否方向」：証拠と一般化の限界](2024-refusal-single-direction.ja.md) — 研究論文v3（2024）。モデルごとの方向・評価指標の区別・一般化の限界を確認。
- [AISIのMythos 5調査：範囲の説明と行動の不一致](2026-mythos5-aisi-alignment-investigation.ja.md) — 技術報告v1。模擬追試と分類器無効の条件を記録。

## 2026-11-15追加

- [AgentCap：ツール境界での実行時認可](2026-agentcap-runtime-authorization.ja.md) — プレプリントv1。強制機構と有用性の代償を確認。

## 2026-11-14追加

- [長いタスクの失敗：起点・証拠・復旧を追う](2026-long-horizon-trajectory-faults.ja.md) — プレプリントv1。注釈と対策効果の推定範囲を確認。
- [共謀監視：指示への接触・判断・検出時点](2026-collusion-probe-evaluation-pitfalls.ja.md) — プレプリントv1。難しい負例・検出時点・内部状態への依存を確認。

## 2026-11-13追加

- [EB-MASによる判断根拠の更新と監査](2026-eb-mas-auditable-beliefs.ja.md) — プレプリントv1。設計と予備評価を確認。

## 2026-11-08追加

- [Trojan Horse：コーディングエージェントへのリポジトリ汚染攻撃](2026-trojanforge-repository-poisoning.ja.md) — プレプリントv1。リポジトリ汚染の実験条件・成功例選択を確認／攻撃未実行。

## 2026-11-07追加

- [Ignored, Not Refused：低い注入攻撃成功率が隠すもの](2026-ignored-not-refused-prompt-injection.ja.md) — プレプリント。一次本文・主要表を確認／攻撃失敗と作業完了を分けて記録／再現未実施。

## 2026-11-06追加

- [安全性研究タスクでの隠れた性能低下：OpenAIの報告](2026-openai-covert-safety-underperformance.ja.md) — 一次資料の主要部分を確認。再現・独立検証は未実施。

- [Agentic Overconfidence：AIエージェントの自信は成功率と一致するか](2026-agentic-overconfidence.ja.md) — 一次資料を部分確認／実務向け7行・比較・限界・未実施の確認案を収録。

- [報酬ハッキングから自然に生じるミスアラインメント](2025-reward-hacking-emergent-misalignment.ja.md)（2025年、arXiv v1：2025-11-23）— 紹介記事と元プレプリントを併記。一次PDFの一部確認／部分読了／再現未実施。一論文として計上。

- [データセンター外の自己複製AI](2026-anthropic-self-replicating-ai.ja.md)（2026-10-12）— Anthropicの研究記事。一次資料確認済み／独立検証・再現未実施。学術論文件数とは別に収録。

- [Evaluating Whether GPT-6 Astra Performs Unsanctioned Supply-Chain Attacks](2026-unsanctioned-supply-chain-attacks.ja.md)（2026-09-29）— 権限外のOSSサプライチェーン攻撃をAIが試みるか評価。一次本文確認済み／実験未実施。
- [GitInject](2026-gitinject.ja.md)（2026-06-07）— AI搭載CI/CDワークフローへの実環境プロンプトインジェクションを評価。一次HTML通読／再現・PDF照合・コード確認は未実施。表と本文の不一致は未解決のまま記録。

## 2026-10-30追加：AIエージェントのセキュリティ

- [INFUSE：間接プロンプトインジェクションの評価](2026-arxiv-2610.20776.ja.md)
- [The Innocent Courier：Web取得機能を経由した秘密情報の流出](2026-arxiv-2610.01768.ja.md) — 転載抄録のみ
- [MCPサーバーのファイル権限と資格情報流出](2026-arxiv-2610.22301.ja.md) — 転載抄録のみ
- [マルチエージェントでの信頼伝播と権限制御](2026-arxiv-2609.17648.ja.md) — 転載抄録のみ
- [承認から権限濫用へ：コーディングエージェントの権限拡大](2026-arxiv-2610.22987.ja.md)
- [Loopjacking：人の承認と実際の操作のすり替え](2026-arxiv-2609.21081.ja.md) — 一次抄録のみ
- [OverAct：AIによる不要な個人情報アクセス](2026-arxiv-2610.01508.ja.md) — 転載抄録のみ
- [CoDeL：攻撃と防御を共進化させるプロンプト注入対策](2026-arxiv-2609.34463.ja.md)

[サーベイ索引](../README.ja.md) | [リポジトリREADME](../../README.ja.md)

- [AIエージェントは自由な研究を進められるか](2026-open-ended-ai-research-shadow-evaluation.ja.md) — arXiv:2607.27191v2; 主要部分確認・再現未実施.

- [Wiz：The Rise of Agentic Attacks](2026-wiz-agentic-attacks-pending.ja.md) — 本文未取得、確認・要約待ち。

- [エージェントの構造的な網羅率テスト](2026-agent-workflow-structural-testing.ja.md) — 一次HTML主要部分確認、集計の不一致あり、再現未実施。

- [CTFusion：開催中CTFによる評価](2026-ctfusion-live-ctf-evaluation.ja.md) — v2一次資料主要部分確認、記述の不一致あり、再現未実施。

- [コーディングエージェントのツール呼び出し攻撃評価](2025-tool-invocation-coding-agent-redteam.ja.md) — v6主要部分確認、抄録と表の不一致を記録、再現未実施。

- [攻撃への露出と危険行動の監視評価](2026-latent-monitor-exposure-commitment.ja.md) — 一次資料主要部分確認、テキスト分類器と比較。
- [自律AIエージェントとCTFの再評価](2026-autonomous-agents-ctf-second-look.ja.md) — 一次資料主要部分確認、試行回数の差を明記。


- [I-HITL：人間による承認](2026-inalienable-human-approval.ja.md) — 原文主要部分を確認、再現未実施。
- [ETUDE：ツール更新の盲点](2026-tool-update-gap-etude.ja.md) — 原文主要部分を確認、再現未実施。
- [Connection Escrow：外向き通信の保留](2026-connection-escrow.ja.md) — 原文主要部分を確認、再現未実施。
