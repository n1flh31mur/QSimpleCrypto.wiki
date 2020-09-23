**Example:**
```cpp
#include <QByteArray>

#include "QX509Store.h"
#include "QX509.h"

int main() {
    /* Load CA certificate */
    QSimpleCrypto::QX509 x509;
    X509* caCertificate = x509_lib.loadCertificateFromFile("CAcert.pem");

    /* Initialize QX509Store */
    QSimpleCrypto::QX509Store store;
    X509_STORE* store = X509_STORE_new();

    /* Set up X509_STORE */
    store.addLookup(store, X509_LOOKUP_file());
    store.addCertificateToStore(store, x509);
    store.setDepth(store, 0);
    store.setFlag(store, X509_V_FLAG_CRL_CHECK);
    store.setPurpose(store, X509_PURPOSE_ANY);
    store.setTrust(store, X509_TRUST_SSL_SERVER);
    store.setDefaultPaths(store);

    /* Load certificate file */
    QFile certFile("Path/To/File/CAcert.pem");
    store.loadLocations(store, certFile);

    /* Free memory */
    X509_free(caCertificate);
    X509_STORE_free(store);
}
```

### Detailed Description

```cpp
bool addCertificateToStore(X509_STORE* store, X509* x509)
```

* **store** - OpenSSL X509_STORE
* **x509** - OpenSSL X509

Returns **true** on success and **false** on failure.

#

```cpp
bool addLookup(X509_STORE* store, X509_LOOKUP_METHOD* method)
```

* **store** - OpenSSL X509_STORE
* **method** - OpenSSL X509_LOOKUP_METHOD. Example: X509_LOOKUP_file

Returns **true** on success and **false** on failure.

#