1. Create X509 Certificate
    - `openssl req -new -newkey rsa:1024 -days 1825 -nodes -x509 -keyout privateKey.key -out cert.crt`
2. Create Connected App
    - Callback URL: localhost:1717
    