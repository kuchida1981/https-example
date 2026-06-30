## Purpose

HTTPS 通信が暗号化されていることを tcpdump/tshark で体験的に確認できる学習シナリオを提供する。

## Requirements

### Requirement: HTTPS 通信の内容が tcpdump で読めないことを確認できる
HTTPS リクエストを `tcpdump` でキャプチャした場合、ペイロードが暗号化されており平文のパス・ヘッダー・ボディが読み取れないことを確認できなければならない (SHALL)。

#### Scenario: HTTPS の暗号化確認
- **WHEN** `tcpdump -i any -A port 443` を実行中に `curl -k https://server/api/data?password=secret` を送信する
- **THEN** tcpdump の出力に `password=secret` が平文で現れない (暗号化されたバイト列のみ)

### Requirement: SNI によりドメイン名が平文で観察できる
HTTPS 通信の TLS ClientHello パケットに SNI (Server Name Indication) フィールドとして接続先ドメイン名が含まれ、`tshark` で取得できなければならない (SHALL)。

#### Scenario: SNI のキャプチャ
- **WHEN** `tshark -i any -Y "tls.handshake.type == 1" -T fields -e tls.handshake.extensions_server_name` を実行中に `curl -k https://server.local/` を送信する
- **THEN** tshark の出力に `server.local` が表示される

#### Scenario: IP アドレスの可視性確認
- **WHEN** `tcpdump -i any port 443` を実行中に HTTPS リクエストを送信する
- **THEN** 接続先の IP アドレスとポート 443 が tcpdump の出力に表示される

### Requirement: 暗号化対象と非対象の対比を体験できる
学習者が同一リクエストを HTTP と HTTPS で送信し、tcpdump の出力を比較することで、暗号化される範囲とされない範囲を体験的に理解できなければならない (SHALL)。

#### Scenario: HTTP vs HTTPS の対比
- **WHEN** 同じパラメータとヘッダーを持つリクエストを HTTP と HTTPS で送信し、それぞれ tcpdump でキャプチャする
- **THEN** HTTP キャプチャには機密情報が平文で現れ、HTTPS キャプチャには現れない
