# Ongoing European DID blockchain developments and comparison with Trustchain [DRAFT]

HackMD: https://hackmd.io/RKrehPFYTNyNf1zt5abU2g

## TLDR

_Laws_
- Digital Europe Programme (DIGITAL) is the current umbrella digital transformation funding programme
- eIDAS regulation came in 2014 for EU (and subsequently a UK version on leaving EU) providing legal weight for digital identity services; Trustchain would need alignment with these regulations

_Scopes_
- EBSI is the overall framework for blockchain, DIDs, VCs and APIs.
- ESSIF aim to facilitate a DID generation system and protocols for the exchange of VCs belonging to IDs in such a way that they are compliant and facilitated with eIDAS regulation

_Wallets_
- eID aims to provide a wallet framework to so that authorities store VCs with a DID
- EBSI develops APIs compliant with eIDAS for system interactions but not wallets themselves

_Blockchains_
- EBSI currently will make use of a Proof-of-Authority Hyperledger Besu IBFT 2.0 blockchain where nodes are maintained by authorities in member states and writing to the blockchain permissioned by Trusted Accreditation Organizations (TAIs) with blocks only made by the validator nodes


_Trust and validation_
- ESSIF and Trustchain have similar proposals and usecases for DID exchanges with similar actors (Trusted Accreditation Organisations = root trust + dDIDs with sufficient permissions, LE = dDIDs with less permissions, Natural persons may be incorporated )


_Differential costs between EBSI and Trustchain_
- Trust is assigned similarly between EBSI and Trustchain and the costs there will be dependent on respective outsourcing of responsibilities to actors (e.g. who makes the wallet software)
- __The key difference is that EBP/EBSI must maintain a secured and trusted validator nodes and query (Remote Procedure Call, RPC) nodes for a functioning blockchain (estimated £0.003 per transaction, see calculation below) but the actual transaction cost is nil. Trustchain does not need to finance a blockchain and nodes for querying (IPFS and bitcoin blockchain are maintained robustly without new infrastructure) but must finance ION transactions (ION quote as low as $0.01 per transaction but will depend on bitcoin transaction cost)__


## Background
### Timeline
- 2014: eIDAS regulations specifying legal requirements on digital exchanges under EU law
- 2016: UK leave EU and incorporates own regulation
- 2018: The European Blockchain Services Infrastructure (EBSI) is a project of the European Blockchain Partnership (EBP) comprising of 29 countries (all EU members states, Norway and Lichtensein) and the EU Commission.
- 2019: eIDAS bridge, prototype implementation of eIDAS seal provision on VC exchanges
- 2021-2027: [Digital Europe Programme (DIGITAL)](https://digital-strategy.ec.europa.eu/en/activities/digital-programme) is a programme of EU funding (€7.5 billion) that aims to accelerate digital transformation across Europe.
- 2023: [eIDAS-2](https://www.thalesgroup.com/en/markets/digital-identity-and-security/government/identity/eidas-regulations)
  - "a major update meaning that each EU Member State must make a digital 'wallet' available to every citizen who wants one"
  - "banks and telcos, will have to accept it as proof of certain personal attributes"
  - Aims to motivate the market to use eID if demand from citizens, expediting the use of eID.

### Partnerships, initiatives and programmes
#### Digital Europe Programme (DIGITAL)
[Digital Europe Programme (DIGITAL)](https://digital-strategy.ec.europa.eu/en/activities/digital-programme) is a programme of EU funding (€7.5 billion) that aims to accelerate digital transformation of public administrations across Europe and help upskill them. DIGITAL provides funding in five key areas: supercomputing, artificial intelligence, cybersecurity, advanced digital skills, and ensuring a wide use of digital technologies across the economy and society, including the building blocks.

##### Building blocks
[Building blocks](https://ec.europa.eu/digital-building-blocks/wikis/display/DIGITAL/Digital+Homepage)
These are being referred to within the DIGITAL programme as:
> A Building Block is an open and reusable digital solution.

The current five mentioned are:
- [eDelivery](https://ec.europa.eu/digital-building-blocks/wikis/x/4ojXGw): exchange electronic data and documents in an interoperable and secure way
- [eID](https://ec.europa.eu/digital-building-blocks/wikis/x/hYXXGw): offer services capable of electronically identifying users across Europe
- [Once Only Principle](https://ec.europa.eu/digital-building-blocks/wikis/x/YYXXGw): reduce administrative burden for individuals and businesses
- [eSignature](https://ec.europa.eu/digital-building-blocks/wikis/x/rITXGw): create and verify electronic, paperless signatures
- [eInvoicing](https://ec.europa.eu/digital-building-blocks/wikis/x/HYPXGw): send and receive electronic invoices with automated processing, in line with the European standard


##### eID
[eID](https://ec.europa.eu/cefdigital/wiki/display/CEFDIGITAL/eID) is a building block of the DIGITAL programme for European citizens providing IDs between member states such that it is inter-operable and seamless.
> It allows citizens to authenticate themselves by using their national eIDs and connecting with their Identity Provider (IdP) from their country. An example:
>  1. A citizen requests an on-line service in another Member State.
>  2. The citizen is requested to authenticate themselves by the on-line service.
>  3. The citizen chooses to authenticate with an eIDAS eID (from their Member State).
>  4. Authentication request is sent to the citizen’s country for authentication, through the eIDAS network, to the citizen’s Identity Provider (IdP) where authentication takes place).
>  5. The authentication result is returned to the service provider.
  Authentication is complete and the citizen can proceed with accessing the service.

 The eID are therefore _state-issued digital identities_ that are usable across EU states/services that operating gateways that accept the ID. The gateways are delivered by _eIDAS-Node_. These identity are not self-sovereign and do not involve a blockchain.


It has three specific components currently:
- [eIDAS eID Profile](https://ec.europa.eu/cefdigital/wiki/display/CEFDIGITAL/eIDAS+eID+Profile): technical specifications posted here will help Member States to develop their own eIDAS-compliant implementation
- [eIDAS regulation](https://ec.europa.eu/cefdigital/wiki/display/CEFDIGITAL/Legislation+in+a+nutshell): the EU wide laws
- [eIDAS-Node](https://ec.europa.eu/cefdigital/wiki/display/CEFDIGITAL/How+to+implement+or+operate+an+eIDAS-Node): information on running an eID node


#### European Blockchain Partnership (EBP)
European Blockchain Partnership (EBP) comprise 29 countries (all EU members states, Norway and Lichtensein) and the EU Commission was set-up in 2018 to develop European wide blockchain solutions.

#### European Blockchain Services Infrastructure ([EBSI](https://ec.europa.eu/digital-building-blocks/wikis/display/EBSIDOC/General), [timeline](https://ec.europa.eu/digital-building-blocks/wikis/display/EBSIDOC/Roadmap))
The European Blockchain Services Infrastructure (EBSI) is a network of distributed blockchain nodes across Europe. EBSI is one part of the DIGITAL programme. EBSI does not plan to build a wallet; the wallet is expected from private sector software, member state and EU-led initiatives. EBSI is the first EU-wide blockchain infrastructure. EBSI is designed as a market-friendly ecosystem based on open standards and a transparent governance model. It will comply with EU regulations GDPR and eIDAS. EBSI has a set of [Core Services APIs](https://ec.europa.eu/digital-building-blocks/wikis/download/attachments/385876155/%28210610%29%28EBSI_Architecture_Explained%29%28v1.02%29.pdf?version=1&modificationDate=1623329489960&api=v2) for interaction between parties and the blockchain: Business app, Wallet, Wallet Library, DID Registry API, DID Authentication API, VC API, ID Hub API, VP API, TSR API, TIR API

#### European Self-Sovereign Identity Framework (ESSIF)
[ESSIF](https://ec.europa.eu/digital-building-blocks/wikis/pages/viewpage.action?pageId=379913698) is a sub-initiaive of EBSI focussing on the Self-Sovereign Identity aspect. Self-sovereign identity is specifically [means](https://ec.europa.eu/digital-building-blocks/wikis/display/EBSIDOC/EBSI+Terminology) that:
  - User must be central to the administration of his/her digital identity
  - User must have ability to use an identity across multiple locations

ESSIF will be compatible with the eIDAS/eID technologies and facilitated through EBSI.

Some useful slides from an SSI meet-up [webinar](https://ssimeetup.org/understanding-european-self-sovereign-identity-framework-essif-daniel-du-seuil-carlos-pastor-webinar-32/).


## EBSI/ESSIF specifics
### EBSI blockchain architecture and APIs
The EBSI nodes composing the network support multiple protocols (pluggable protocols) and a full set of APIs. The main protocols supported at the moment are [Hyperledger Besu (with IBFT 2.0 consensus)](https://besu.hyperledger.org/en/stable/HowTo/Configure/Consensus-Protocols/IBFT/) and [Fabric](https://hyperledger-fabric.readthedocs.io/en/release-2.2/ledger/ledger.html). Description for in besu:
> Besu implements the IBFT 2.0 proof of authority (PoA) consensus protocol. IBFT 2.0 is supported for existing private networks, but QBFT is the recommended enterprise-grade consensus protocol for private networks. In IBFT 2.0 networks, approved accounts, known as validators, validate transactions and blocks. Validators take turns to create the next block. Before inserting the block onto the chain, a super-majority (greater than 66%) of validators must first sign the block. Existing validators propose and vote to add or remove validators. You can create a private network using IBFT.

Further explanation of IBFT is available [here](https://github.com/ethereum/EIPs/issues/650) but can be summarised as follows:
- The blockchain is maintained by a set of _validator_ nodes
- These nodes take it in turns to begin a new block
- Transactions are submitted to network and added to the block
- Once a supermajority (2/3) of validators agree on the block, it's added and locked
- Therefore the system is tolerant to 1/3 failing validator nodes and at least 4 nodes are required to ensure fault tolerance and functionality

Key point: Validator nodes must be _trusted_ and therefore are on at least the same level of trust as a Trusted Accreditation organisations (e.g. dDID issuers in Trustchain). Robustness to a validator node becoming corrupted could be attained by validator nodes being spread out among different member states?


_Extensive documentation for EBSI v2 is [here](https://ec.europa.eu/digital-building-blocks/wikis/display/EBSIDOC/EBSI+Documentation+Home)_


### ESSIF illustrated high-level scope
An illustrated use-case for person, legal entity and registration authorities using DIDs and interacting with the blockchain.

Table of roles:
| Role                                     | Description                                                                                                                                                                                                                                                                                                            |
|------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Issuer                                   | This term refers to a party that creates and issues Verifiable Credentials (e.g. Verifiable IDs or Verifiable Attestations) to Holders.                                                                                                                                                                                |
| Holder                                   | This term refers to a party who is "holding" (or storing) Verifiable Credentials that have been issued to them by an Issuer.                                                                                                                                                                                           |
| Verifier                                 | This term refers to a party who requests/verifies Verifiable Credentials (e.g. Verifiable IDs or Verifiable Attestations), such as to provide a service.                                                                                                                                                               |
| Relying Party                            | This term refers to a party who requires data / relies on Verifiable Credentials such as to provide a service. Usually this term used interchangeable with the term "Verifier".                                                                                                                                        |
| ESSIF Onboarding Service (EOS)           | This term refers to a function/service an organisation can perform to onboard Natural Persons and Legal Entities to the EBSI ESSIF ledger (DID Registry) if has the required authorization based on a classical identification means (that provide the required level of assurance as defined by relevant regulations) |
| Trusted Issuer (TI)                      | This term refers to an organisation that is authorised to issue certain types of VC (based on an accreditation by a TAO) and is listed in a relevant TIR.                                                                                                                                                              |
| Trusted Accreditation Organisation (TAO) | This term refers to an organisation authorised to accredit other entities to issue certain types of VCs and is listed in a relevant TAOR.                                                                                                                                                                              |


![essif_illustration](https://ec.europa.eu/digital-building-blocks/wikis/download/attachments/379913698/essif-v2.0.png?version=1&modificationDate=1620746383332&api=v2)



### ESSIF relation to EBSI v2 DID registry API details
> EBSI based their credential schemas in the W3C verifiable credential standard and DID Document standard

Details of the specific DID API process can be found [here](https://ec.europa.eu/digital-building-blocks/wikis/display/EBSIDOC/DID+Registry+API).
![did_api_diagram](https://ec.europa.eu/digital-building-blocks/wikis/download/attachments/374833523/DID%20Registry%20Contract%20data%20model%20-%20Global%20Illustration.png?version=1&modificationDate=1619611901870&api=v2)

### Example of usecases
Two helpful example usecases for registering DIDs for natural persons and Trusted Issuers
- [Natural Person Onboards On ESSIF](https://ec.europa.eu/digital-building-blocks/wikis/pages/viewpage.action?pageId=379913702)
- [Register an ESSIF Onboarding Service (EOS) on the ESSIF Onboarding Service Registry](https://ec.europa.eu/digital-building-blocks/wikis/pages/viewpage.action?pageId=379913711)

### EBSI/ESSIF FAQ
- _Who can write a DID to the ledger_?
  - Anyone that has _received permission_ from Trusted Accreditation Organisations (TAIs). The blockchain itself proceeds through validator nodes using proof-of-authority to process valid transactions (they have permission and meet other necessary requirements to be [valid](https://besu.hyperledger.org/en/1.3.8/Concepts/Transactions/Transaction-Validation/))
- _Who verifies the identity of a DID? Who controls the ledger?_
  - Trusted Accreditation Organisations (TAIs) and authorised legal entities.
- _How does a party become a validator?_
  -  Validator nodes can approve new validator nodes and remove current validator nodes
- _Who can/is required to run a blockchain node?_
  - Member states must run secure trusted validator nodes. Additional nodes that can query the hyperledger must also be run (RPC nodes) but these do not have the same level of trust and security required because they do not have permission to write.
- _Who can become a Trusted Accreditation Organisation (TAI)?_
  - Some examples are worked through [here](https://ec.europa.eu/digital-building-blocks/wikis/display/EBSIDOC/On-boarding+legal+entities+-+example) with a [diagram](https://ec.europa.eu/digital-building-blocks/wikis/download/attachments/489652758/onboarding-relationships.png?version=1&modificationDate=1644327230841&api=v2). Similar to dDID issuing.
- _How are DIDs onboarded_?
  - Similar process to Trustchain, examples of onboarding [usecase](https://ec.europa.eu/digital-building-blocks/wikis/pages/viewpage.action?pageId=379913702)


#### EBSI Software details
- [Revocation process described for EBSI v1](https://ec.europa.eu/digital-building-blocks/wikis/pages/viewpage.action?pageId=385876822) references [software](https://github.com/decentralized-identity/universal-resolver/#drivers) and [here](https://github.com/WebOfTrustInfo/rwot8-barcelona/blob/master/topics-and-advance-readings/Universal-DID-Operations.md)


- [General EBSI v2 docs](https://ec.europa.eu/digital-building-blocks/wikis/display/EBSIDOC/)


- [API description](https://api.test.intebsi.xyz/docs/libraries/did-resolver) and [playground resolver](https://api.test.intebsi.xyz/docs/tools/did-resolver) (e.g. try resolving "did:ebsi:zub5ZZUfHLLptCduwEy8xRj"): the API library details for various components EBSI and the ESSIF can be used in this resolver tool to demonstrate the API input and outputs




#### Relationship between eID, eIDAS and EBSI/ESSIF
- eID aims to provide a framework for wallets to manage and distribute VCs using DIDs with ESSIF and verified with the EBP blockchain. A [worked example from V1 of eID](https://ec.europa.eu/digital-building-blocks/wikis/display/EBSIDOC/%5Barchived%5DEuropean+Self+Sovereign+Identity) with [codebase](https://ec.europa.eu/digital-building-blocks/code/projects/EBSI/repos/self-sovereign-identity/browse).
- eID will aim to use EBSI/ESSIF infrastructure to produce/verify DID.
- The signature of the public institution in the interaction provides the _eIDAS seal_ (legally binding the DID/ID transaction).


#### Costs of systems
- Maintenance of DID/dDID integrity and trust network (both)
- Admin/maintenance of validator nodes (EBSI). How many validators are required to serve a country/Europe?
- Running of queryable blockchain nodes (EBSI). How many nodes are required to serve Europe?
- ION transactions (Trustchain)
- Software for writing and reading with ION (Trustchain?)

##### Back of the envelope
To estimate costs, we consider three components for EBSI and Trustchain:
- Transaction costs
- Query costs
- Developer costs


###### EBSI
_Required nodes_
- We consider:
  - `transactions` as writes or edits of keys committed to the blockchain by the _validator node_ of the country (simplification as there may be filtering nodes)
  - `queries` as lookups in the blockchain handled by _RPC nodes_
- We consider a country around the size of the UK (67 million people)
- We assume that the both types of node have typical server loading of around 100 requests per second
- We assume that a person in society will perform around _5 transactions per year_(to change/add/revoke a key) and _1 query per day_ (e.g. to check a VC for some reason, like buying alcohol)
- This leads to _335,229,452_ transactions per year and _24,471,750,000 queries per year_
- Given the above node interaction frequencies, if evenly spread out over a day, this is 775 per second for all RPC nodes and 11 per second for validator node
- The country needs around 8 RPC nodes and 1 validator node at these rates.
- If in fact the loading is much larger (e.g. everyone wants to buy alcohol between 5pm and 6pm, or add a key between 9am-10am), then the __number of RPC nodes is 186__ and __validator nodes is 2.5__ (although realistically it may only be possible to have a single validator node per country due to besu performance limits)

_Costs_
- We assume that the validator nodes need:
  - 10 experienced admin
  - typical computer and electricity prices
  - Total around £1m per year
- We assume that the 186 RPC nodes need:
  - 4 admin
  - typical computer and electricity prices
  - Total around £1.5m per year

- __With these total costs, dividing by the number of transactions we get:__
    - __£0.003 per transaction__
    - __£0.00006 per query__


- If we additionally assume that a developer team (which reasonably might be expected to Trustchain too) is required for software maintenance:
  - E.g. 20 junior developers, 10 senior developers, 4 managers
  - Total around £2m per year
- We then estimate that:
  - £0.00825 per transaction
  - £0.00008 per query

###### Trustchain
- Trustchain relies on ION to write transactions to the bitcoin blockchain and it is suggested that costs can be __£0.0082 ($0.01) per transaction__
- Querying the blockchain would have no cost attached so would be effectively __$0 per query__ as the current IPFS and blockchain nodes can be used without cost

For the same number of transaction this would give a __total cost per year of around £2.7m__ excluding developers.


#### Key similarities and differences
_Similarities_
- Both systems rely on some sort of issuer of trust for the DID
- Both need APIs and conformance with W3C
- Both will have some admin burden

_Differences_
- EBSI runs its own blockchain; Trustchain relies on other blockchain(s)
- EBSI does not make wallets but provides APIs; Trustchain may develop wallets and software to interact with ION


#### Table comparing the systems

| Property                          | Definition                                                               | EBSI/ESSIF                                                                                                                                                                                                                                         | Trustchain                                                                                                                                                                                         |
|-----------------------------------|--------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Aim                               | Goal of the project                                                      | Framework for DID and VCs, integration with EBSI, compliance with eIDAS, functionality with eID                                                                                                                                                    | Software for natural persons and legal entities to provide DIDs and VCs without any new blockchain implementation.                                                                                 |
| Self-administration of identity   | Individuals are able to issue their own DID                              | Yes                                                                                                                                                                                                                                                | Yes                                                                                                                                                                                                |
| Consensus mechanism in blockchain | Mechanism by which blockchain operates                                   | Hyperledger Besu IBFT 2.0, proof-of-authority (PoA), a set of trusted validator nodes commit transactions                                                                                                                                          | Proof-of-work (PoW) with bitcoin via ION but can use any blockchain in priniciple with sidetree                                                                                                    |
| Trust mechanism                   | Mechanism by which keys and identities are trusted                       | Validator nodes are trusted to be non-compromised. Actors become designated Trusted Accrediation Organizations (TAI) and Trusted Issuers that are responsible for assigning trust to keys. They will have reputational and legal responsibilities. | Actors become trusted through downstream trust transactions from the root. Reputation and legal action at stake in the signing a DID or VC                                                         |
| Permission to write               | Who can write to ledger                                                  | Permissioned, only validator nodes write blocks but transactions can be submitted by all parties once authorised by upstream trusted authorities (TAIs and TIs)                                                                                    | Permissionless, but trust will only be identified if link to root trust                                                                                                                            |
| Nodes                             | The identity of all participating nodes is known                         | Yes, each member state runs known validator nodes                                                                                                                                                                                                  | No, but identity is not required to run the blockchain                                                                                                                                             |
| Robustness and security           | Ability for blockchain to tolerate faults and security breaches          | Yes, distrbuted across member states, but if > 1/3 validator nodes are compromised then the ledger is broken                                                                                                                                       | Yes, bitcoin has been shown to be robust over time and highly costly to fraud due to PoW                                                                                                           |
| Decentralized                     | No centralized store of the blockchain                                   | Yes, insofar as member states run their own hyperledger nodes. No in the sense that the validator nodes are few and possessed by central authorities.                                                                                              | Yes, relies on the bitcoin blockchain                                                                                                                                                              |
| Scalable                          | Support for high-throughput and high number of nodes                     | Yes, but only tested up to [30 validators](https://besu.hyperledger.org/en/stable/HowTo/Configure/Consensus-Protocols/IBFT/#maximum-number-of-validators). Connection to hyperledger node required to query.                                       | Yes, the trust network is held in the blockchain so essentially is limited by the ability to identify a path to root trust node. Any computer with Trustchain software could query the Trustchain. |
| Open                              | Open source code implementations                                         | Yes, APIs all public and Hyperledger Besu IBFT 2.0 open source                                                                                                                                                                                     | Yes, planned                                                                                                                                                                                       |
| Sustainable                       | Energy efficiency                                                        | Energy use is proportional to the energy consumption of the nodes being run for validation and querying                                                                                                                                            | Energy consumption is proportionate to the number of ION transations and the operation of querying the Trustchain                                                                                  |
| Interoperable                     | Based upon standards and technical specifications (i.e. eIDAS compliant) | Yes, a principle of the EBSI design                                                                                                                                                                                                                | Yes, can be agnostic to key specifications                                                                                                                                                         |
| Issuers of DIDs                   | Who and how are DIDs issued                                              | Anyone but needs registration authority to incorporate into blockchain                                                                                                                                                                             | Anyone, but ability to issue dDIDs is a flexible parameter to be specified                                                                                                                         |
| Revokation mechanisms             | How are DIDs revoked                                                     | Revokation can be performed by natural persons, legal entities or registration authorities                                                                                                                                                         | Revokation can be anyone and will be automatically transitive downstream                                                                                                                           |
| Credential schemas                | How are verifiable credentials implemented                               | EBSI based their credential schemas in the W3C verifiable credential standard and DID Document standard                                                                                                                                            | [W3C](https://www.w3.org/TR/vc-data-model/#proofs-signatures)                                                                                                                                      |
| Provision of VCs                  | Who provides verified credentials                                        | Anyone with accredited DID                                                                                                                                                                                                                         | Anyone granted sufficient trust level in Trustchain                                                                                                                                                |
| Central operational cost          | Components that will drive the operational cost of the system            | Running nodes, administration associated with maintaining trusted accrediters and issuers (registration authorities)                                                                                                                               | Cost of ION transactions, administration costs for authorizers of DIDs and issuers of VCs                                                                                                          |
