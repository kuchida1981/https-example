## Purpose

README が学習者を step-by-step でガイドし、セットアップから各学習ステップの実行・観察まで一貫して導く構成を定義する。

## Requirements

### Requirement: README が step-by-step の学習ガイドを提供する
`README.md` は環境のセットアップから 4 つの学習ステップまでを順に説明し、学習者が上から順に実行するだけで体験できる構成でなければならない (SHALL)。

#### Scenario: README の構成
- **WHEN** 学習者が README を開く
- **THEN** 「セットアップ」→「Step 1: HTTP 傍受」→「Step 2: HTTPS 暗号化確認」→「Step 3: SNI の可視化」→「Step 4: MitM 復号化」の順に説明が並んでいる

### Requirement: 各ステップに実行するコマンドと期待する観察結果が明示される
各ステップには「Terminal A で実行するコマンド」と「Terminal B で実行するコマンド」、および「ここで何が見えるか」の説明が含まれなければならない (SHALL)。

#### Scenario: 2 ターミナル構成の明示
- **WHEN** 学習者が各ステップを読む
- **THEN** キャプチャ用コマンド (Terminal A) とリクエスト用コマンド (Terminal B) が区別して記載されている

#### Scenario: 観察結果の説明
- **WHEN** 学習者がコマンドを実行した後
- **THEN** README の「観察ポイント」に「何がどこに見えるか / 見えないか」の説明がある

### Requirement: 各ステップで学ぶ概念が簡潔に説明される
各ステップの冒頭に、そのステップで体験する概念の一文説明が含まれなければならない (SHALL)。実装詳細ではなく「何を確認するか」にフォーカスする。

#### Scenario: 概念説明の存在
- **WHEN** 学習者が Step 3 (SNI) のセクションを読む
- **THEN** 「HTTPS でも接続先のドメイン名は暗号化されない」という趣旨の説明が冒頭にある

### Requirement: セットアップ手順に前提条件が記載される
README の冒頭に動作に必要な前提条件（Docker、Docker Compose）が記載されなければならない (SHALL)。

#### Scenario: 前提条件の記載
- **WHEN** 学習者が README を開く
- **THEN** 「前提条件: Docker と Docker Compose がインストールされていること」の旨が最初に記載されている

### Requirement: README に構成の説明が含まれる
README はディレクトリ構成とDocker サービス構成の説明を含まなければならない (SHALL)。学習者が「何がどこにあるか」「各サービスが何をするか」を把握できることが目的である。

#### Scenario: ディレクトリ構成の記載
- **WHEN** 学習者が README を開く
- **THEN** プロジェクトのディレクトリツリーと各ファイル・ディレクトリの役割が記載されている

#### Scenario: Docker サービス構成の記載
- **WHEN** 学習者が README を開く
- **THEN** `server` と `mitm` の各サービスが何をするか、どのポートで動作するかが説明されている

#### Scenario: ネットワーク構成の説明
- **WHEN** 学習者が README を開く
- **THEN** 学習者のコマンド・server コンテナ・mitm コンテナ間のトラフィックの流れが ASCII 図または文章で説明されている
