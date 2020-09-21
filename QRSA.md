**Example:**
```cpp
#include <QByteArray>
#include <openssl/pem.h>
#include <openssl/rsa.h>

#include "QRSA.h"

int main() {
    QSimpleCrypto::QRSA rsa;
    RSA* rsaStructure = rsa.generateRsaKeys(2048, RSA_F4);

    rsa.savePublicKey(rsaStructure, "publicKey.pem");
    rsa.savePrivateKey(rsaStructure, "privateKey.pem", "password", EVP_aes_256_cbc());

    EVP_PKEY* publicKey = rsa.getPrivateKeyFromFile("publicKey.pem");
    EVP_PKEY* privateKey = rsa.getPrivateKeyFromFile("privateKey.pem", "password");

    QByteArray encrypted = rsa.encrypt("Hello World!", rsaStructure, PUBLIC_ENCRYPT, RSA_PKCS1_PADDING);
    QByteArray decrypted = rsa..decrypt(encrypted, rsaStructure, PRIVATE_DECRYPT, RSA_PKCS1_PADDING);

    EVP_PKEY_free(publicKey); /// Note: EVP_PKEY must be cleaned before RSA, in other case, app can crush
    EVP_PKEY_free(privateKey); /// Note: EVP_PKEY must be cleaned before RSA, in other case, app can crush
    RSA_free(rsaStructure);
}
```

### Detailed Description

```cpp
RSA* generateRsaKeys(const int& bits, const int& rsaBigNumber)
```

* **bits** - **RSA** key size
* **rsaBigNumber** - The exponent is an odd number, typically **3**, **17** or **65537**

Returns **OpenSSL RSA** structure.
Returned value must be cleaned up with **'RSA_free()'** to avoid memory leak.

#

```cpp
void savePublicKey(RSA *rsa, const QByteArray& publicKeyFileName)
```

* **rsa** - **OpenSSL RSA** structure 
* **publicKeyFileName** - Public key file name

```cpp
void QSimpleCrypto::QRSA::savePrivateKey(RSA* rsa, const QByteArray& privateKeyFileName, QByteArray password, const EVP_CIPHER* cipher)
```

* **rsa** - **OpenSSL RSA**
* **privateKeyFileName** - Private key file name
* **password** - Private key password
* **cipher** - Can be used with **OpenSSL EVP_CIPHER (ecb, cbc, cfb, ofb, ctr) - 128, 192, 256**. Example: **EVP_aes_256_cbc()**