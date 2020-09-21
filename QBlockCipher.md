**Example:**
```cpp
#include <QByteArray>

#include "QBlockCipher.h"

int main() {
    QSimpleCrypto::QBlockCipher blockCipher;

    QByteArray key3 = "AABBCCEEFFGGHHKKLLMMNNOOPPRRSSTT";
    QByteArray iv3 = "AABBCCEEFFGGHHKKLLMMNNOOPPRRSSTT";
    QByteArray salt = blockCipher.generateRandomBytes(8);

    QByteArray encrypted = blockCipher.encryptAesBlockCipher("Hello World!", key, iv, "password", salt, 14, EVP_aes_256_cbc(), EVP_sha512());
    QByteArray decrypted = blockCipher.decryptAesBlockCipher(encrypted, key, iv, "password", salt, 14, EVP_aes_256_cbc(), EVP_sha512());
}
```

### Detailed Description

```cpp
QByteArray QSimpleCrypto::QBlockCipher::encryptAesBlockCipher(QByteArray data, QByteArray key, QByteArray iv, QByteArray password, QByteArray salt, const int& rounds, const EVP_CIPHER* cipher, const EVP_MD* md)
```

* ** ** -
* ** ** -
* ** ** -
* ** ** -
* ** ** - 
* ** ** -
* ** ** -
* ** ** -

Returns encrypted data

#

```cpp
QByteArray QSimpleCrypto::QBlockCipher::decryptAesBlockCipher(QByteArray data, QByteArray key, QByteArray iv, QByteArray password, QByteArray salt, const int& rounds, const EVP_CIPHER* cipher, const EVP_MD* md)
```

* ** ** -
* ** ** -
* ** ** -
* ** ** -
* ** ** - 
* ** ** -
* ** ** -
* ** ** -

Returns decrypted data