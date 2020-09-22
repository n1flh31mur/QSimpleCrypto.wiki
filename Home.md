To get started, you need to add [**OpenSSL**](https://www.openssl.org/source/) library to your project, without it, library won't work.

You can download [**OpenSSL**](https://www.openssl.org/source/) on:
* **Qt Maintenance Tool** (downloaded files will be in **Qt/Tools/** folder)
* [**OpenSSL site**](https://www.openssl.org/source/).

After building library, you need to link library to your project.

#

### Build

```
cd <projectDirecoty>
qmake QSimpleCrypto.pro 
make
```

#

### More information about classes: 
* [QAEAD](https://github.com/bru74lw1z4rd/QSimpleCrypto/wiki/QAEAD)
* [QBlockCipher](https://github.com/bru74lw1z4rd/QSimpleCrypto/wiki/QBlockCipher)
* [QRSA](https://github.com/bru74lw1z4rd/QSimpleCrypto/wiki/QRSA)
* [QX509](https://github.com/bru74lw1z4rd/QSimpleCrypto/wiki/QX509)
* [QX509Store](https://github.com/bru74lw1z4rd/QSimpleCrypto/wiki/QX509Store)