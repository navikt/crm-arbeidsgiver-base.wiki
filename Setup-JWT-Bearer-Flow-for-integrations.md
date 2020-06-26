1. Create X509 Certificate
``` #!bash
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365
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

Keystore.ks is the final keystore needed for Salesforce. You may need to rename the file extension to .jks before uploading to Salesforce.

See the [documentation](https://docs.oracle.com/cd/E35976_01/server.740/es_admin/src/tadm_ssl_convert_pem_to_jks.html) for further details.

2. Create Connected App
    - Callback URL: localhost:1717
    