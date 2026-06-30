## Purpose

mitmproxy を使った HTTPS 復号の仕組みと CA 信頼モデルを体験的に学べるシナリオを提供する。

## Requirements

### Requirement: mitmproxy を経由した HTTPS リクエストが送信できる
学習者が `curl` の `--proxy` オプションで mitmproxy を指定し、HTTPS リクエストを server へ転送できなければならない (SHALL)。

#### Scenario: プロキシ経由のリクエスト
- **WHEN** `curl --proxy http://mitm:8080 -k https://server/api/data` を実行する
- **THEN** server からのレスポンスが返り、mitmproxy がリクエスト・レスポンスを記録する

### Requirement: CA 未信頼時に証明書エラーが発生する
mitmproxy の CA を信頼していない状態で `-k` なし の curl を実行すると証明書エラーが発生しなければならない (SHALL)。この体験が「CA 信頼モデル」理解の入口となる。

#### Scenario: CA 未信頼時のエラー
- **WHEN** `curl --proxy http://mitm:8080 https://server/api/data` (-k なし) を実行する
- **THEN** `SSL certificate problem: unable to get local issuer certificate` のようなエラーが表示される

### Requirement: mitmproxy CA を信頼することで HTTPS が復号される
mitmproxy の CA 証明書をクライアントに追加すると、証明書エラーなしに HTTPS 通信が確立し、mitmproxy がリクエスト・レスポンスの内容を復号して表示できなければならない (SHALL)。

#### Scenario: CA 信頼後の復号確認
- **WHEN** mitmproxy の CA 証明書 (`mitmproxy-ca-cert.pem`) を取得し、`curl --proxy http://mitm:8080 --cacert mitmproxy-ca-cert.pem https://server/api/data` を実行する
- **THEN** エラーなくレスポンスが返り、mitmproxy のログにリクエストヘッダーとボディが平文で記録される

### Requirement: mitmproxy の CA 証明書を学習者が取得できる
学習者が `docker exec` または volume mount 経由で mitmproxy の CA 証明書ファイルを取得する手順が提供されなければならない (SHALL)。

#### Scenario: CA 証明書の取得
- **WHEN** 学習者が README の手順に従い `docker cp mitm:/home/mitmproxy/.mitmproxy/mitmproxy-ca-cert.pem .` を実行する
- **THEN** ホスト上に `mitmproxy-ca-cert.pem` が保存される
