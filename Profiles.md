# 3Box Profiles

## Overview
Profiles are how user data is organized in 3Box, and make it simple to store and share user data. 
Shared profiles simplifies the onboarding experience for decentralized applications by providing users with a streamlined registration process, while providing developers with a convenient, simple-to-query dataset where they can learn more about the user. 

Dapps can also create and save a private Profile in 3Box for their own use.

Private data saved in 3Box is governed by user consent, which means the user is in control.

## Benefits

### Onboard rich user profiles with one click. (Conveniently get user data)
Because onboarding new users to your dapp is difficult. (Get user data. Facebook Connect value proposition.)
* A single, convenient way to access all relevant user data upon first arrival
* A public profile (where I can get things like name, photo, and linked accounts)
* A private profile (where I can get things like email)
* A simple way to skim and query this data

### Store user data in a decentralized and interoperable way. (Securely set user data)
We enable you to improve and/or decentralize your dapp’s data infrastructure.
* A way to add data to profiles that is free
* A way to add data to profiles that avoids naming collisions

## Profile Types

### Ethereum Profile
The 3Box dapp will allow users to create an Ethereum profile, add public and private data to it, and view their network activity.

#### Public User Profile
The public Ethereum Profile contains data that helps others identify and trust you on the network. This data is particularly helpful when considering search and discoverability on p2p platforms.

##### Name
The user can choose to identify as whatever he/she/it wants. Names are non-unique. They're similar to a twitter name (not a twitter handle).

##### Photo
The user can choose to identify as whatever he/she/it wants. Photos are non-unique.

##### DID
The Decentralized Identifier associated with the user's 3Box.

##### Ethereum Address
The Ethereum address of the user.

##### Linked Accounts
Other public accounts controlled by the user. Can include LinkedIn, Twitter, GitHub, etc.

#### Private User Profile

##### Email Address

### Dapp Profile

#### Private Profile Only

## Partners

### Work Markets
We received the most traction from p2p task and work platforms, so we decided to focus on delivering Profiles specific to their needs first.

#### Bounties.Network
Want a public profile that they can share with other related applications like Gitcoin. Also would like to avoid needing to verify emails. Want simple onboarding and activation.

#### TMNT
Want an easy way to access a TMNT user’s work-related, and work-adjacent profile, consisting mainly of their past activity in a nicely packaged format so they can display it in their dapp. Also interested in decentralizing their app data from a neo4.js db to make it more available.







Profiles Supported in MVP Guides
Ethereum Profile
Public
Name
Address
DID
Photo
Linked Accounts
Private
Email
Dapp Profile 1
Information
Activity
Dapp Profile 2
...
Solution Components
Client library that allows dapps to set, get, remove data
Server that keeps track of orbit-db instance hashes
Core IPFS/Orbit-DB DB
Web3 compatible consent flow
Developer schemas/guides
3Box Dapp UI to create a profile, add information, and view activity
Assumptions/Risks
Security Model
Our web3 and security architecture is palatable to our customers of using the same key/message for every dapp. At least for the MVP. It’s my assumption we will have to move to iFrame/Oauth at some point but I’d like to delay that as long as possible.

Encrypted data on IPFS is tolerable?
Data Model
Key-Value is enough for our use case? How can we add indexing keywords?
Data Permissioning Granularity
Is just encrypting the single “private store” enough? Do dapps want to encrypt down to the value stored?
New User Onboarding Flow
We can incrementally onboard users in a fairly seamless, non-jarring way via Web3 MM popup, and then convert them to later create a public profile.

We can get customers signed up this way?
3Box Dapp Utility and Delight
Users don’t hate our dapp. They find the ability to create a public profile useful, and the ability to see their activity delightful.
Data Aggregation and Standardization is Inconvenient
Web3 data Is inconvenient to source and analyze, so developers don’t use it. (wide underadoption) 
Developers aren’t using publicly available activity data because it’s inconvenient (blockchains are bad data analytics structures), and really most of this information is only relevant to display in the UI when the user is using their dapp. (they need single source w/ index/query)
Activity Data
Dapp devs find it useful to get activity data from 3Box, even if they could get it elsewhere.
Definition of Success
Validate the Use Case
Integrate (verbal commit, or actual) with Bounties and TMNT. Others become interested and our community begins to grow. 
Validate the core architectural decisions.
We can build it and it works.

^^ Validate some questions above.
