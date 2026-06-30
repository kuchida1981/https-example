FROM mitmproxy/mitmproxy:latest

EXPOSE 8080

CMD ["mitmdump", "--listen-host", "0.0.0.0", "--listen-port", "8080", "--ssl-insecure", "--flow-detail", "3"]
