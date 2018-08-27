# Overview
3Box is a distributed database that supports public and private data for Ethereum users. All data is publicly available, but private data can only be decrypted by those to whom the user has provided permission. 

### Create an Ethereum Profile
Go to https://www.3box.io to create an Ethereum Profile. 

### Integrate with 3Box
Install 3box-js to support 3Box data in your dapp.

## Components
3box consists of two major components `3box-root-hash-tracker` which is a server component and `3box-js` which is a client side library. Together they are used to keep track of user data stored in `orbit-db` instances.

### 3box-js (3Box Client)
3box-js is the client side library used to read, write, and delete public and private data associated with the user.

[*3box-js data structure specification*](./3BOX-JS-DATA-STRUCTURE.md)

[*3box-js api specification*](./3BOX-JS-API.md)

### 3box-root-hash-tracker (3Box Node)
The root hash tracker is a server utilizing a REST-API that is used to associate an Ethereum address with its latest IPFS Root Hash.

[*3box-root-hash-tracker specification*](./3BOX-ROOT-HASH-TRACKER.md)


