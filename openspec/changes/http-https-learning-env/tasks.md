## 1. Docker 環境のセットアップ

- [x] 1.1 `docker-compose.yml` を作成し、server・mitm の 2 サービスを定義する
- [x] 1.2 server サービスに `NET_RAW`・`NET_ADMIN` ケイパビリティを付与する
- [x] 1.3 server と mitm が通信できる Docker ネットワーク (`learn-net`) を設定する

## 2. server コンテナの構築

- [x] 2.1 `server/Dockerfile` を作成し、nginx + tcpdump + tshark をインストールする
- [x] 2.2 `openssl` で自己署名証明書 (有効期限 10 年) を生成し `server/certs/` に配置する
- [x] 2.3 `server/nginx.conf` を作成し HTTP(:80) と HTTPS(:443) を設定する
- [x] 2.4 学習用エンドポイント `/api/data` が JSON を返すように nginx を設定する
- [x] 2.5 `docker compose up` 後に `curl http://localhost/` が通ることを確認する
- [x] 2.6 `docker compose up` 後に `curl -k https://localhost/` が通ることを確認する

## 3. mitm コンテナの構築

- [x] 3.1 `mitm/Dockerfile` を作成し、mitmproxy をインストールする
- [x] 3.2 mitmproxy が起動時に CA 証明書を生成し `:8080` でリッスンするよう設定する
- [x] 3.3 `docker cp mitm:/home/mitmproxy/.mitmproxy/mitmproxy-ca-cert.pem .` で CA 証明書が取得できることを確認する

## 4. 学習シナリオの動作確認

- [x] 4.1 Step 1: `tcpdump -A port 80` で HTTP の平文（クエリパラメータ・ヘッダー・ボディ）が見えることを確認する
- [x] 4.2 Step 2: `tcpdump -A port 443` で HTTPS のペイロードが暗号化されて読めないことを確認する
- [ ] 4.3 Step 3: `tshark` で HTTPS TLS ClientHello から SNI (ドメイン名) が取得できることを確認する
- [ ] 4.4 Step 4a: CA 未信頼の状態で `curl --proxy http://mitm:8080 https://server/api/data` が証明書エラーになることを確認する
- [ ] 4.5 Step 4b: CA 証明書追加後に `curl --cacert mitmproxy-ca-cert.pem --proxy http://mitm:8080 https://server/api/data` が成功し mitmproxy に復号ログが出ることを確認する

## 5. 学習ガイド (README) の作成

- [ ] 5.1 `README.md` に前提条件（Docker・Docker Compose）とセットアップ手順を記載する
- [ ] 5.2 ディレクトリ構成（ツリーと各ファイルの役割）を README に記載する
- [ ] 5.3 Docker サービス構成（server・mitm の役割・使用ポート）とトラフィックの流れを ASCII 図で README に記載する
- [ ] 5.4 Step 1 (HTTP 傍受): Terminal A (tcpdump) と Terminal B (curl) のコマンドと観察ポイントを記載する
- [ ] 5.5 Step 2 (HTTPS 暗号化確認): 同様に Terminal A・B コマンドと HTTP との対比を記載する
- [ ] 5.6 Step 3 (SNI の可視化): tshark コマンドと「ドメイン名は平文で見える」の説明を記載する
- [ ] 5.7 Step 4 (MitM 復号化): CA 証明書取得手順・エラー体験・CA 追加後の成功を段階的に記載する
