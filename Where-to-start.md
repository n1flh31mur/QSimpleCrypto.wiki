To get started, you need to add [**OpenSSL**](https://www.openssl.org/source/) library to your project, without it, library won't work.

You can download [**OpenSSL**](https://www.openssl.org/source/) on:
* **Qt Maintenance Tool** (downloaded files will be in **Qt/Tools/** folder)
* [**OpenSSL site**](https://www.openssl.org/source/).

#

### Build

```
cd <projectDirecoty>
qmake QSimpleCrypto.pro 
make
```

#

### More information about classes: 
* AEAD
* QBlockCipher
* QRSA
* QX509
* QX509Store