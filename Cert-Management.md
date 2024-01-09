## Openssl link cert to key
`openssl pkcs12 -export -certpbe PBE-SHA1-3DES -keypbe PBE-SHA1-3DES -nomac -inkey privatekey.key -in certificate.crt -out domain.name.pfx`  
For dumb devices like Cisco ASA ...  
`openssl pkcs12 -export -inkey privatekey.key -in certificate.crt -out domain.name.pfx`