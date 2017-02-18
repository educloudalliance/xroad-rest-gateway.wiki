REST Gateway supports message level encryption. The use of encryption requires that service provider and consumer exchange their public keys (provider => ```SPPUB```, consumer => ```SCPUB```) as REST Gateway does not currently offer any mechanism for that. The encryption/decryption process is explained below.

* Consumer Gateway generates one time symmetric AES-128 key ```K1``` that's used for encrypting the message payload.
* ```K1``` is then encrypted using service provider's public key ```SPPUB```.
* Encrypted data, encrypted ```K1``` and initialization vector are added to the message payload.

```
<request>
    <encrypted>nYZYpsPsN+9gqlZScmYsAMQdWUiCFi...EY0e2oPHJWxAbHn4qMzzuC2VmORvhuapEzUsq2+XXkg==</encrypted>
    <key>hTDsRrsowRk+qvV9OnWDvnPHrmb/JUvFRR+t...SKVcX2gnH91NXY/+1kV4A==</key>
    <iv>iVVpqECe1ZLm7LLcGoq7gg==</iv>
</request>
```

* Provider Gateway decrypts the one time symmetric AES-128 key ```K1``` using its private key ```SPPRI```.
* Message data is then decrypted using ```K1``` and initialization vector.
* Provider Gateway then calls the information system using the plain text message data.
* Provider Gateway generates an new one time symmetric AES-128 key ```K2``` that's used for encrypting the response message.
* ```K2``` is then encrypted using service consumer's public key ```SCPUB```.
* Encrypted response, encrypted ```K2``` and initialization vector are added to the response message's payload.

```
<request>
    <encrypted>nYZYpsPsN+9gqlZScmYsAMQdWUiCFi...EY0e2oPHJWxAbHn4qMzzuC2VmORvhuapEzUsq2+XXkg==</encrypted>
    <key>hTDsRrsowRk+qvV9OnWDvnPHrmb/JUvFRR+t...SKVcX2gnH91NXY/+1kV4A==</key>
    <iv>iVVpqECe1ZLm7LLcGoq7gg==</iv>
</request>
    <response><ts1:encrypted>poc3v2yBkHar...xIXLQu9kicblCHdyCqnkKgR3M1XtDxZKwQ==</encrypted>
    <key>HpVFE7e6y2JEt8Z/2/4IX9nwEwqLgTYp...bdlxkFaj0WDDBQiGCCurA==</key>
    <iv>ykbXPforotsFQAVSh9wI+A==</iv>
<response>
```


* Consumer Gateway decrypts the one time symmetric AES-128 key ```K2``` using its private key ```SCPRI```.
* Response message's data is then decrypted using ```K2``` and initialization vector.
* Plain text response data is then returned to the client side information system.

## Configuration

* Generate RSA key pair for Consumer Gateway.

```
keytool -genkey -keyalg RSA -alias consumerpri -keystore consumerkeystore.jks -storepass consumerks -validity 360 -keysize 2048
```

* Export the public key.

```
keytool -export -alias consumerpri -keystore consumerkeystore.jks -rfc -file consumer.cer
```

* Generate RSA key pair for Provider Gateway.

```
keytool -genkey -keyalg RSA -alias providerpri -keystore providerkeystore.jks -storepass providerks -validity 360 -keysize 2048
```

* Export the public key.

```
keytool -export -alias providerpri -keystore providerkeystore.jks -rfc -file provider.cer
```