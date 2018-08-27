# Overview
3Box is a distributed database that supports public and private data for Ethereum users. All data is publicly available, but private data can only be decrypted by those to whom the user has provided permission. 

#### Create an Ethereum Profile
Go to https://www.3box.io to create an Ethereum Profile. 

#### Read an Ethereum Profile
Install 3box-js to support 3Box in your dapp.

## Components
3box consists of two major components `3box-root-hash-tracker` which is a server component and `3box-js` which is a client side library. Together they are used to keep track of user data stored in `orbit-db` instances.

### 3box-js (3Box Client)
3box-js is the client side library used to read, write, and delete public and private data associated with the user.

[*3box-js data structure specification*](./3BOX-JS-DATA-STRUCTURE.md)

[*3box-js api specification*](./3BOX-JS-API.md)

### 3box-root-hash-tracker (3Box Node)
The root hash tracker is a server utilizing a REST-API that is used to associate an Ethereum address with its latest IPFS Root Hash.

[*3box-root-hash-tracker specification*](./3BOX-ROOT-HASH-TRACKER.md)

# Architecture
3Box utilizes a mostly decentralized approach to user data management on web3. 

## Root Hash
The User Hash is a hash of the Root Object, therefore this changes with every update to the user's 3Box. The 3box-root-tracker keeps track of the latest User Hash for each Ethereum address.

Each user has its own separate IPFS data structure in 3box. This data structure consists of thee parts; the public profile, the private data store, and a root object that points to the latest versions of these. As long as the user has access to the hash of the root object it can retrieve the entire data store from the ipfs network.


## Root Object
The root object is an IPLD formatted IPFS object that contains a link to the latest hash of the public profile and a link to the latest hash of the private data store. It has the following structure:

```js
{
  profile: {"/" : "zdpuAufy3hawb25akerURtR81y7D4BKfdxfqbpYZ7cJGjwgFW"},
  datastore: {"/" : "zdpuAufy3hawb25akerURtR81y7D4BKfdxfqbpYZ7cJGjwgDS"}
}
```

## Public Profile
The public profile is an IPLD formatted IPFS object containing public information about the user, such as name and picture. We use the Profile scheme from <http://schema.org/>, with extensions by [Blockstack](https://github.com/blockstack/blockstack.js/tree/master/src/profiles), and using IPLD links. 

We start with just the items `name` and `image`. Note that the `image` field is an array.

```js
{
  "@context": "http://schema.org/",
  "@type": "Person",
  "name" : "Christian",
  "image" : [{"@type": "ImageObject", "contentUrl": {"/" : "QmXXXX"}}].
}
```

## Private Data Store
The private data store is an orbit-db KV-store with additional encryption. The encryption scheme for adding a key-value entry would work as follows:

* Generate a random salt and store it encrypted (see below) under the `3BOX_SALT` plain text key.
* Compute the `key` by taking `h(PLAIN_KEY | salt)`
* Generate a random nonce `n`
* Add padding to `PLAIN_VALUE` so that its length is a multiple of `24`
* Compute the ciphertext: `nacl.secretbox(PLAIN_VALUE, n, secretKey)`
* Encode `value` as `{ nonce: Base64(n), ciphertext: Base64(ciphertext) }`

We can now store `key` and `value` in the orbit-db KV-store using the `put` method.

Optionally we can add an index of encrypted keys to the db.






