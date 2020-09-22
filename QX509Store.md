**Example:**
```cpp
#include <QByteArray>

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

    EVP_PKEY_free(publicKey); 
    EVP_PKEY_free(privateKey); 
    RSA_free(rsaStructure);
}
```

### Detailed Description

```cpp
RSA* generateRsaKeys(const int& bits, const int& rsaBigNumber)
```