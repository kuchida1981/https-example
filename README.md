# HTTP/HTTPS 学習環境

curl と tcpdump/tshark を使って HTTP/HTTPS 通信の「何が見えて何が見えないか」を体験的に学ぶ Docker 環境

## 前提条件

- Docker と Docker Compose がインストールされていること

## ディレクトリ構成

```
.
├── docker-compose.yml     # 環境定義
├── server/
│   ├── Dockerfile         # nginx + tcpdump + tshark + openssl
│   └── nginx.conf         # HTTP(:80) と HTTPS(:443) の設定
├── mitm/
│   └── Dockerfile         # mitmproxy (MitM プロキシ)
└── README.md              # 本ファイル
```

## 構成の説明

- **server コンテナ**: nginx が HTTP:80 と HTTPS:443 で待機。tcpdump/tshark 入り
- **mitm コンテナ**: mitmproxy が :8080 で待機。独自 CA を持ち HTTPS を復号できる
- 学習時のコマンドはホストから `docker compose exec server ...` で server コンテナ内で実行する（`docker compose up -d` で起動済みであること）

```
                    【通常の通信】
  ホスト (curl)  ───────────────────────►  server コンテナ
                       HTTP / HTTPS            nginx :80 / :443

                    【MitM シナリオ】
  ホスト (curl)  ──────►  mitm コンテナ  ──────►  server コンテナ
                          mitmproxy :8080         nginx :443
                          ↑ここで復号・再暗号化
```

## セットアップ

```bash
git clone <このリポジトリ>
cd https-example
docker compose up -d
```

## 学習ステップ

---

### Step 1: HTTP 通信の傍受

このステップで学ぶこと: HTTP は暗号化されないため、パスワードやヘッダーがそのまま流れる。

#### Terminal A（キャプチャ用）
```bash
docker compose exec server tcpdump -i eth0 -A port 80
```

#### Terminal B（リクエスト用）
```bash
docker compose exec server curl 'http://localhost/api/data?password=secret' \
  -H 'Authorization: Bearer token123' \
  -d '{"user": "alice"}'
```

#### 観察ポイント
Terminal A に `password=secret`、`Authorization: Bearer token123`、リクエストボディが平文で表示される。

---

### Step 2: HTTPS 通信の暗号化確認

このステップで学ぶこと: HTTPS は通信内容を暗号化するため、同じ情報を送ってもパケットキャプチャでは読めない。

#### Terminal A（キャプチャ用）
```bash
docker compose exec server tcpdump -i eth0 -A port 443
```

#### Terminal B（リクエスト用）
```bash
docker compose exec server curl -k 'https://localhost/api/data?password=secret' \
  -H 'Authorization: Bearer token123' \
  -d '{"user": "alice"}'
```

#### 観察ポイント
Terminal A には暗号化されたバイト列のみ表示され、`password=secret` や `Authorization` は現れない。Step 1 との対比を確認する。

---

### Step 3: SNI の可視化（HTTPS でもドメイン名は見える）

このステップで学ぶこと: HTTPS でも TLS ハンドシェイクの ClientHello に接続先ドメイン名（SNI）が平文で含まれる。

#### Terminal A（SNI キャプチャ用）
```bash
docker compose exec server tshark -i lo \
  -Y 'tls.handshake.type == 1' \
  -T fields \
  -e tls.handshake.extensions_server_name
```

#### Terminal B（リクエスト用）
```bash
docker compose exec server curl -k https://localhost/api/data
```

#### 観察ポイント
Terminal A に `localhost` が表示される。HTTPS で内容は暗号化されていても、「どのホストに接続したか」は第三者から観察可能。

---

### Step 4: HTTPS の MitM 復号化

このステップで学ぶこと: クライアントが攻撃者の CA を「信頼」してしまうと、HTTPS 通信でも内容を復号されてしまう。

#### 4-1. CA 証明書を取得する

ホスト側で実行し、mitm コンテナから証明書を取得します。
```bash
docker cp mitm:/home/mitmproxy/.mitmproxy/mitmproxy-ca-cert.pem ./mitmproxy-ca-cert.pem
```

また、取得した証明書を server コンテナへコピーします。
```bash
docker cp ./mitmproxy-ca-cert.pem server:/tmp/mitmproxy-ca-cert.pem
```

#### 4-2. CA 未信頼のまま接続 → エラーになることを確認

```bash
docker compose exec server curl --proxy http://mitm:8080 https://server/api/data
# → SSL certificate problem: unable to get local issuer certificate
```

##### 観察ポイント
mitmproxy は独自 CA で署名した証明書を提示するが、クライアントはその CA を知らないためエラーになる。これが「正常な」HTTPS の挙動。

#### 4-3. CA を信頼してから接続 → 復号される

```bash
docker compose exec server curl \
  --proxy http://mitm:8080 \
  --cacert /tmp/mitmproxy-ca-cert.pem \
  https://server/api/data
```

別のターミナルで mitmproxy のログを見る:
```bash
docker logs mitm
```

##### 観察ポイント
リクエストとレスポンスの内容が mitmproxy のログに平文で記録される。CA を信頼させることで、攻撃者は HTTPS 通信を「透過的に」読み取れる。
