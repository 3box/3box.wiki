# Overview
The private data store is an orbit-db KV-store with additional encryption. 

# Encryption Scheme
The encryption scheme for adding a key-value entry would work as follows:

1. Generate a random salt and store it encrypted (see below) under the `3BOX_SALT` plain text key.
2. Compute the `key` by taking `h(PLAIN_KEY | salt)`
3. Generate a random nonce `n`
4. Add padding to `PLAIN_VALUE` so that its length is a multiple of `24`
5. Compute the ciphertext: `nacl.secretbox(PLAIN_VALUE, n, secretKey)`
6. Encode `value` as `{ nonce: Base64(n), ciphertext: Base64(ciphertext) }`

# Storage
We can now store `key` and `value` in the orbit-db KV-store using the `put` method.

# Indexing
Optionally we can add an index of encrypted keys to the db.