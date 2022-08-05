---
type: slide
slideOptions:
  theme: white
  transition: slide
---

<style>
.reveal {
  font-size: 28px;
}
mark.red {
    color:#ff0000;
    background: none;
}
</style>


# Trustchain Update

_TDI Research and Development Stand-Up, July 28th 2022_

_TDI REG team_
 
Note:
Test slide notes

---

## What's Trustchain?

<span style="font-size:70%;">

- Trustchain is a proposed approach to the problem of how to build a **decentralised Public Key Infrastructure** (PKI), which is essential for decentralised identifiers (DID) systems.

- Extenstion to the W3C standard for DIDs that enables **downstream DIDs** (dDID) to create **chains of trust**.

</span>

<center>
<img src="https://camo.githubusercontent.com/4cb7af41635cf71c956a91386f1a82465316c91385fdc10cbe17060f27d27ecd/68747470733a2f2f692e696d6775722e636f6d2f72747268554b792e706e67" height=400>
</center>

---

## Phase 0: Requirements and use cases

Output on the trustchain [Wiki](https://github.com/alan-turing-institute/trustchain/wiki): 

<!-- ![](https://i.imgur.com/d6IEPIB.png) -->
<center>
<img align="middle" src="https://i.imgur.com/d6IEPIB.png" height=500>
</center>

<!-- 
---
## Phase 1: Standards and protocol development

Until end of August 2022

- Research around W3C standards for DIDs/Verfiable Credentials (VCs).
- Compare with European implementation of onboarding ESSIF.
- First attempts with ION to create an publish DIDs. 
- Key question: How to incorporate the proof of ownership by the upstream entity into a dDID. Options:
  
  1. Bring proof of ownership (i.e. signature) into DID document itself
  4. Express ownership through a combination of operations which can only be performed by the owner/controller of a DID.
  5. Seperate document that contains proof (European approach), which has to be stored on data registry. 


Note:
ION runs on top of the bitcoin blockchain and makes it possible to anchor of DIDs on the chain -->


---

## Phase 1: Protocol development and scoping technical stack (ION)

Until end of August 2022

- Research around W3C standards for DIDs/Verfiable Credentials (VCs).

- Key protocol questions to address:
    1. Assigning identity of the upstream entity
    2. Handling updates and revocation
    3. Capturing the proof of ownership (signature) of upstream entity 
    4. Limiting permissions granted to the dDID subject (e.g. can they create further dDIDs)

- Practical usage of ION to create and publish DIDs and identifying how to express Trustchain requirements with the available tools.  
 

Note:
ION runs on top of the bitcoin blockchain and makes it possible to anchor of DIDs on the chain

Specifics around the proof of ownership:
  1. Bring proof of ownership (i.e. signature) into DID document itself
  2. Express ownership through a combination of operations which can only be performed by the owner/controller of a DID.
  3. Seperate document that contains proof (European approach), which has to be stored on data registry. 

---


## Phase 2: Prototype Software Development


Timeline
- End of December 2022: Command line Trustchain DID (e.g. create, publish, resolve, revoke, verify using REG code)

- End of March 2023:
  - A **desktop full client** capable of root DID and downstream DID creation, publication, resolution & verification.
  - A **mobile light client** for users, capable of dDID resolution & verification, and storage & presentation of VCs. 

- Future work: Full mobile client 
  - A **mobile client for verifiers**, capable of dDID resolution & verification, and VC verification.
  - Federated systems




