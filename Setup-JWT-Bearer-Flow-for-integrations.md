1. Create X509 Certificate
    - `openssl req -new -newkey rsa:1024 -days 1825 -nodes -x509 -keyout privateKey.key -out cert.crt`
2. Create Connected App
    - Enable OAuth Settings
        - true
    - Callback URL
        - `localhost:1717`
    - Use digital signatures
        - Upload cert.crt
    - Selected OAuth Scopes
        - `Access and manage your data (api)`
        - `Perform requests on your behalf at any time (refresh_token, offline_access)`
    - Require Secret for Web Server Flow
        - true
3. Create a JKS Keystore
    - ```#!bash
cat cert.pem key.pem > combinedKey.pem		
openssl pkcs12 -export -out eneCert.pkcs12 -in combinedKey.pem		
keytool -genkey -keyalg RSA -alias endeca -keystore truststore.ks		
keytool -delete -alias endeca -keystore truststore.ks		
keytool -import -v -trustcacerts -alias endeca-ca -file cert.pem -keystore truststore.ks		
keytool -genkey -keyalg RSA -alias endeca -keystore keystore.ks		
keytool -delete -alias endeca -keystore keystore.ks		
keytool -v -importkeystore -srckeystore eneCert.pkcs12 -srcstoretype PKCS12 -destkeystore keystore.ks -deststoretype JKS		
mv keystore.ks keystore.jks
```
3. Upload cert to JKS keystore on the server that will perform the callout
4. Generate a JWT on the server that will perform the callout and sign it with the private key (`privatekey.key`)
