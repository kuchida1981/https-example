## Context

新規プロジェクト。HTTP/HTTPS 通信の仕組みを体験学習するための Docker ベースの環境を一から構築する。学習者は `curl` と `tcpdump/tshark` の 2 ターミナル構成で手を動かしながら各ステップを進める。Phase 1 のスコープはアプリケーション層（何が見えて何が見えないか）に絞り、TLS ハンドシェイク詳細は Phase 2 以降とする。

## Goals / Non-Goals

**Goals:**
- `docker compose up` 一発で学習環境が起動する
- `curl` のみでリクエストを送り、`tcpdump/tshark` でパケットを観察できる
- HTTP 平文傍受・HTTPS 暗号化確認・SNI 可視化・MitM 復号化の 4 シナリオを体験できる
- MitM シナリオで「CA を信頼しないとエラー」→「CA を追加すると通る」を体験できる

**Non-Goals:**
- ブラウザを使った操作（curl のみ）
- TLS ハンドシェイクの詳細解説（Phase 2）
- 公的 CA・証明書チェーンの説明（Phase 3）
- 本番環境での利用

## Decisions

### D1: サーバーは nginx + 自己署名証明書

nginx は HTTP(:80) と HTTPS(:443) を単一コンテナで提供できる。自己署名証明書は `openssl` で生成し、コンテナビルド時に組み込む。

**代替案**: Caddy (自動 HTTPS)、Python の http.server → 学習目的では nginx の設定ファイルが透明性が高く教材として適切。

### D2: MitM プロキシは mitmproxy

mitmproxy は独自 CA を持ち、`--mode transparent` または `--listen-port` で動作する。Web UI (`mitmweb`) も提供するが、Phase 1 では CLI (`mitmdump`) のみ使用する。

**CA 信頼のシナリオ設計**:
```
① curl https://server/...  →  証明書エラー (mitmproxy CA を信頼していない)
② curl --cacert /certs/mitmproxy-ca.pem https://server/... → 成功 + 復号確認
```
「なぜ CA を追加したら通るのか」という疑問が Phase 2 への自然な橋渡しになる。

### D3: パケットキャプチャは tcpdump + tshark の両立

- `tcpdump -A` で生パケット（Step 1-2 の平文/暗号化対比に使用）
- `tshark` で TLS ClientHello の SNI フィールドを抽出（Step 3 に使用）

両ツールは capture サービスのコンテナ（または server コンテナ内）に含める。

### D4: Docker ネットワーク構成

```
┌──────────────────────────────────────────────────┐
│  docker network: learn-net                        │
│                                                   │
│  server (nginx)                                   │
│    HTTP  :80  → コンテナ内でキャプチャ可能        │
│    HTTPS :443                                     │
│                                                   │
│  mitm (mitmproxy)                                 │
│    :8080 → server へ転送                          │
│                                                   │
│  ※ 学習者はホストから docker exec で              │
│     curl / tcpdump を実行する                     │
└──────────────────────────────────────────────────┘
```

学習者はホストの shell から `docker exec server curl ...` または `docker exec server tcpdump ...` を実行する。コンテナ内でキャプチャすることで、ホスト OS の権限差異を排除する。

### D5: ディレクトリ構成

```
.
├── docker-compose.yml
├── server/
│   ├── Dockerfile
│   ├── nginx.conf
│   └── certs/          # 自己署名証明書 (gitignore 対象にしない、学習素材として)
├── mitm/
│   └── Dockerfile      # mitmproxy + CA cert エクスポート
└── README.md           # step-by-step 学習ガイド
```

## Risks / Trade-offs

- **[Risk] tshark の権限問題** → コンテナを `--cap-add NET_ADMIN NET_RAW` で起動する。`docker-compose.yml` に明示。
- **[Risk] 自己署名証明書の有効期限** → `openssl` で 10 年の期限を設定し、学習環境として十分な期間を確保する。
- **[Trade-off] MitM は明示的プロキシ方式 (`--cacert`)** → 透過プロキシ方式よりセットアップが単純で、「CA を信頼する行為」が学習者に見える。

## Open Questions

- Step 3 (SNI) の `tshark` コマンドは `tls.handshake.extensions_server_name` フィールドで取れるか、実機確認が必要
- mitmproxy の CA 証明書ファイルを `docker exec` でコピーする方法か、volume mount にするか（実装時に決定）
