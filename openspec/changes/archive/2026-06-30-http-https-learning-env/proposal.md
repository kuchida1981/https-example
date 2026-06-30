## Why

HTTP/HTTPS 通信の仕組みを「手を動かしながら」体験・理解するための学習環境がない。概念を読むだけでなく、パケットキャプチャや中間者プロキシを通じて「何が見えて、何が見えないか」を自分の目で確認できる環境を Docker で構築する。

## What Changes

- Docker Compose で HTTP・HTTPS サーバー、MitM プロキシ、パケットキャプチャを一括起動できる学習環境を新規作成する
- Step-by-step の README (学習ガイド) を用意し、`curl` と `tcpdump/tshark` を使って通信を手動で観察する手順を提供する
- 以下 4 つの学習ステップをカバーする:
  1. **HTTP 傍受** — 平文通信のパケットキャプチャ
  2. **HTTPS 傍受** — 暗号化により内容が読めないことの確認
  3. **SNI の可視化** — HTTPS でもドメイン名は平文で流れることの確認
  4. **MitM 復号化** — mitmproxy を使った HTTPS 復号化体験（CA 信頼の概念を含む）

## Capabilities

### New Capabilities

- `docker-environment`: HTTP/HTTPS サーバー・MitM プロキシ・パケットキャプチャツールを含む Docker Compose 環境
- `http-intercept`: HTTP 通信の傍受と平文確認のシナリオ
- `https-intercept`: HTTPS 暗号化の確認と SNI の可視化シナリオ
- `mitm-decryption`: mitmproxy を使った HTTPS 復号化と CA 信頼モデルの体験シナリオ
- `learning-guide`: 上記シナリオを順に学ぶ step-by-step README

### Modified Capabilities

(なし — 新規プロジェクト)

## Impact

- **新規ファイル**: `docker-compose.yml`、`nginx.conf`、`certs/`、`README.md` など
- **外部依存**: Docker / Docker Compose、mitmproxy、tshark、nginx
- **スコープ外 (Phase 2 以降)**: TLS ハンドシェイク詳細、公的 CA の説明
