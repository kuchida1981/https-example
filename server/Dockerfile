FROM nginx:bookworm

# パッケージリスト更新と必要なツールのインストール
RUN apt-get update && \
    echo "wireshark-common wireshark-common/install-setuid boolean false" | debconf-set-selections && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
    tcpdump \
    tshark \
    openssl \
    curl \
    && rm -rf /var/lib/apt/lists/*

# 証明書用ディレクトリの作成と証明書の生成
RUN mkdir -p /etc/nginx/certs && \
    openssl req -x509 -nodes -days 3650 \
    -newkey rsa:2048 \
    -keyout /etc/nginx/certs/server.key \
    -out /etc/nginx/certs/server.crt \
    -subj "/CN=localhost" \
    -addext "subjectAltName=IP:127.0.0.1,DNS:localhost,DNS:server"

COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 80 443
