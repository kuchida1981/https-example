## Purpose

Docker Compose を使って HTTP/HTTPS 学習環境を一括起動し、パケットキャプチャツールを含む server コンテナを提供する。

## Requirements

### Requirement: Docker Compose で環境が一括起動できる
`docker compose up` を実行すると、学習に必要なすべてのサービス（HTTP/HTTPS サーバー、MitM プロキシ）が起動しなければならない (SHALL)。

#### Scenario: 環境の起動
- **WHEN** 学習者が `docker compose up` を実行する
- **THEN** server コンテナと mitm コンテナが正常に起動し、ネットワークが構成される

#### Scenario: HTTP エンドポイントの疎通確認
- **WHEN** 学習者が `docker exec server curl http://localhost/` を実行する
- **THEN** nginx が HTTP レスポンスを返す

#### Scenario: HTTPS エンドポイントの疎通確認
- **WHEN** 学習者が `docker exec server curl -k https://localhost/` を実行する
- **THEN** nginx が HTTPS レスポンスを返す (自己署名証明書のため `-k` が必要)

### Requirement: server コンテナにパケットキャプチャツールが含まれる
server コンテナには `tcpdump` および `tshark` がインストールされていなければならない (SHALL)。

#### Scenario: tcpdump の利用
- **WHEN** 学習者が `docker exec server tcpdump --version` を実行する
- **THEN** tcpdump のバージョン情報が表示される

#### Scenario: tshark の利用
- **WHEN** 学習者が `docker exec server tshark --version` を実行する
- **THEN** tshark のバージョン情報が表示される

### Requirement: server コンテナが NET_RAW ケイパビリティを持つ
tcpdump/tshark がパケットキャプチャを実行できるよう、server コンテナは `NET_RAW` および `NET_ADMIN` ケイパビリティを持たなければならない (SHALL)。

#### Scenario: tcpdump によるキャプチャ実行
- **WHEN** 学習者が `docker exec server tcpdump -i any -c 5` を実行する
- **THEN** 権限エラーなくパケットキャプチャが開始される
