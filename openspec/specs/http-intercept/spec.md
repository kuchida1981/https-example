## Purpose

tcpdump を使って HTTP 通信の内容を平文で観察できる学習シナリオを提供する。

## Requirements

### Requirement: HTTP 通信の内容が tcpdump で平文確認できる
HTTP リクエストのパス、クエリパラメータ、ヘッダー、ボディが `tcpdump` のキャプチャ結果に平文で現れなければならない (SHALL)。

#### Scenario: クエリパラメータが平文で見える
- **WHEN** `tcpdump -i any -A port 80` を実行中に `curl http://server/?password=secret` を送信する
- **THEN** tcpdump の出力に `password=secret` が平文で含まれる

#### Scenario: リクエストヘッダーが平文で見える
- **WHEN** `tcpdump -i any -A port 80` を実行中に `curl http://server/ -H "Authorization: Bearer token123"` を送信する
- **THEN** tcpdump の出力に `Authorization: Bearer token123` が平文で含まれる

#### Scenario: リクエストボディが平文で見える
- **WHEN** `tcpdump -i any -A port 80` を実行中に `curl http://server/ -d '{"secret":"value"}'` を送信する
- **THEN** tcpdump の出力に `{"secret":"value"}` が平文で含まれる

### Requirement: 学習用 HTTP エンドポイントが存在する
nginx は学習シナリオで使用するエンドポイント (`/api/data`) を提供しなければならない (SHALL)。

#### Scenario: エンドポイントへのアクセス
- **WHEN** `curl http://server/api/data` を実行する
- **THEN** JSON 形式のレスポンスが返る
