# Claude Codeとマルチエージェントハーネス入門ハンドブック

Language: [English](README.md) | [한국어](README_ko.md) | [日本語](README_ja.md) | [Español](README_es.md)

AI初心者向けの多言語（韓国語・英語・日本語・スペイン語）ハンドブックです。Claude Desktop Appを標準ツールとして、AIエージェントチームの概念から実際に作って使うところまでを、コピー可能なコマンドとインラインSVG図解でわかりやすく学びます。

## 🌐 オンラインハンドブックを読む
👉 **[オンラインハンドブック](https://5throck.github.io/intro-to-ai-harness/)**

> **注記:** オンラインハンドブックはページ内の言語切り替えメニューから韓国語・英語・日本語・スペイン語で閲覧できます。

## 💻 実習環境の準備

実習環境のセットアップスクリプトは、別の [5throck/setup](https://github.com/5throck/setup) リポジトリで管理されています。まずリポジトリをクローンします。

```bash
git clone https://github.com/5throck/setup.git
cd setup
```

全体の手順とOS別の操作は、[セットアップガイド](https://5throck.github.io/intro-to-ai-harness/setup/SETUP_ja.html)を参照してください。

## 📚 カリキュラム / 目次
- **第1章 · なぜAIエージェントチームが必要なのか？** — AIトレンド、単一AI vs マルチエージェント、ハーネスの概念
- **第2章 · Claude Desktop Appの使い始め方** — インストール、サブスクリプション、プロジェクト、初回対話、Artifacts
- **第3章 · 実習環境の構築** — OS別インストールスクリプトと検証
- **第4章 · マルチエージェントハーネスの概念** — エージェント、スキル、ワークフロー、PMオーケストレーション
- **第5章 · `ai-workspace-standards`を探索する** — リポジトリ構造、L0→L1→L2、バリアント、共通コントラクト
- **第6章 · co-consult: AIコンサルティングの実践** — 7フェーズワークフロー、チーム構成シナリオ
- **第7章 · co-deck: AIプレゼンテーションの実践** — 11段階パイプライン、テーマ/スタイル、ゲート承認
- **第8章 · co-consult + co-deck統合パイプライン** — レポート + 発表資料の統合実習
- **第9章 · デザインの基礎** — デザイン品質とアクセシビリティ
- **第10章 · 多言語運用** — 多言語アーキテクチャとコンテンツ品質
- **第11章 · エージェントの作成と変更** — エージェントファイル形式、agent-lifecycle-manager
- **第12章 · スキルの作成と変更** — スキルファイル形式、skill-lifecycle-manager
- **第13章 · 独自のエージェントチームを構築する** — team-builder 5ステップワークフロー
- **第14章 · ワークフローと自動化を理解する** — /syncコマンド、Git/GitHub、Hook、CI/CD
- **第15章 · 次のステップ** — コミュニティ、学習リソース、活用シナリオ、FAQ
- **付録 A–G** — リモートアクセス、Claude Code CLI、低コストバックエンド、韓国のオープンデータ、リポジトリコンテキスト、Hermes Agents、ワークスペースアーキテクチャ
- **コース概要 & 講義ガイド** — 学習目標、日程別スケジュール、進行ノート

## 📖 次の学習ステップ

入門を終えたら、[Multi-Agent Harness Engineering Handbook](https://5throck.github.io/multi-agent-harness-handbook/)でガバナンス、ワークスペースのバリアント、マルチエージェントの実習をさらに学べます。

## 🎯 対象バージョン
- 例はハンドブックで説明する環境に基づきます。ツールの機能と運用規則は変わるため、適用前に公式ドキュメントと現在の [`ai-workspace-standards`](https://github.com/5throck/ai-workspace-standards) を確認してください。

## 📜 ライセンス
- **ハンドブックコンテンツ**: [CC BY-NC-SA 4.0](LICENSE) (表示 - 非営利 - 継承 4.0 国際)
