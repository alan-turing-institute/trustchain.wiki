# Trustchain Use Cases

This document describes primary and secondary digital identity use cases that will be supported as by the Trustchain prototype. See [#345](https://github.com/alan-turing-institute/trustworthy-id/issues/345) for background.

These use cases were chosen following a review of the W3C standards documents for [Decentralised Identifiers](https://www.w3.org/TR/did-core/) and [Verifiable Credentials](https://www.w3.org/TR/vc-data-model/), and the [[Trustchain proposal | Trustchain-proposal]]. They have been chosen to cover a range of situations requiring different levels of complexity, (non-)transferability, and privacy. Primary use cases will have a use case diagram and will be included in the first prototype.

1. Proof of age
2. Digital degree certificate
3. Cross-border verification
4. Visa application sponsorship
5. Slack access for Turing guests

## Primary Use Cases

### Proof of Age
This is a simple case of a relatively low risk use case, in which the User must prove to the Verifier that they are over a certain age. For example, in order to purchase alcohol in the UK, a User would have to prove that they are over 18.

**Diagram:**

[![](https://mermaid.ink/img/pako:eNptkk1uwyAQha8yYlNHSi-AqkiV44VXjZLY3XhD7bGDZMCFcaUoyt0L_onTJgghxPuYeTNwYaWpkHHm8LtHXeJWisYKVWjwoxOWZCk7oQmyBISDrHNkUahEk6TzI5UGKHWuR_soHuOgHm3vqDwJqZ8kGXK4Z5fzIOVoZS1neVzT180mSzjsQwWOoNqmW4g-NAJJheCQ-m5VTMmyxNPHmMOnlYQDG412F8QT6RIujyHaWWNq8PO9wdVdVg4H2WiPjGf5eBafRNuibjDgS8ycw86iw1DL3YVgZo_OtD84Ne7FDb7-IkPl57G4pYPw9mU3UTxsvT0vOqitUbd3AjJwq2-Ol9_C_XduVNei78tBtJPzebA1U2iVkJX_LJegFYxOqLBg3G8rrEXfUsEKffVo31WCMKkkGct4LVqHayZ6MoezLhkn2-MMTR9uoq6_lAzQ4g)](https://mermaid.live/edit#pako:eNptkk1uwyAQha8yYlNHSi-AqkiV44VXjZLY3XhD7bGDZMCFcaUoyt0L_onTJgghxPuYeTNwYaWpkHHm8LtHXeJWisYKVWjwoxOWZCk7oQmyBISDrHNkUahEk6TzI5UGKHWuR_soHuOgHm3vqDwJqZ8kGXK4Z5fzIOVoZS1neVzT180mSzjsQwWOoNqmW4g-NAJJheCQ-m5VTMmyxNPHmMOnlYQDG412F8QT6RIujyHaWWNq8PO9wdVdVg4H2WiPjGf5eBafRNuibjDgS8ycw86iw1DL3YVgZo_OtD84Ne7FDb7-IkPl57G4pYPw9mU3UTxsvT0vOqitUbd3AjJwq2-Ol9_C_XduVNei78tBtJPzebA1U2iVkJX_LJegFYxOqLBg3G8rrEXfUsEKffVo31WCMKkkGct4LVqHayZ6MoezLhkn2-MMTR9uoq6_lAzQ4g)

**Entities involved:**
- Upstream entity: "Root" of Trustchain that creates downstream DID (dDID) for the **Issuer** of a VC
- Issuer: An entity that creates a VC for an end-user (e.g., attests that somebody is over 18 years of age)
- Verifier: An entity that verifies a VC (e.g., a seller that is required to check a buyer is over 18)
- User: A buyer that needs to prove that they are over 18
- Trustchain: The "chain" of DIDs written to the blockchain via ION + documents stored in IPFS.



### Digital degree certificate

This use case consists of a situation in which an organisation, such as a university, can issue a digital degree certificate to an individual, which can then be verified by a third party, such as a prospective employer.

Functionally, this is very similar to the proof-of-age use case. Non-transferability is arguably more of an issue here, so some additional thought may be required as to how it can be verified that the person in possession of the VC is the person it was granted to.

### Cross-border verification

See [Technical notes](https://hackmd.io/RCCCX0PrShWx-cTrEWNJtg) for further details on interoperability.

This is a more complex use case.

Cross-border verification involves a citizen of "Country A" verifying their identity in "Country B", which has an interoperable but independent national identity system. There are three stages involved:
1) Resident of Country A enrols in digital ID system as normal in country A
2) Country A enters into a trust agreement with country B which allows Issuers (or at least the issuer in question) from Country A to be verified (trusted) in country B.
3) Resident A has identity verified by Verifier in Country B 

**Diagram:**

[![](https://mermaid.ink/img/pako:eNqNlNuK2zAQhl9lKlg2Cwlk0waK6QYSJxe52ZYc3BtDUeyxI7AlV5K3hGXfvSPFSZwTrC5E4vk8-uefkd9ZolJkATP4t0aZ4FTwXPMylkCr4tqKRFRcWliMgRtYoBEpSvtnfE2sZx5ZV8Zq5OVMWmF3t8C55-bG1KhvxVehi690bWyy5UJeE9HEERFqkQnKMbklZnJDTAPud42JBZ1vOoN-vwvPQ9oGw-HTPujWq7IIWuRbCyoj1QH8lAhWlAgGbV2dyPm4NxpR_QEZRD4aC-l0PoXOOd9KTSy9sQoD-K0FneLwzsGRhkOZxvJC6vP3_l4mCf7av9RaYHaU-qp0yQsgFTOpVVFS06BD_768AJ3VdYEXiMJWioWTNG_V4Co4I3yZCyKWIpf08n2dg28HS2m7J5N6FJA6i3rfbBjnGtEpPTfKe_s5dO9p-9mkd2jNxeM2erMEPxADV8LdCiJSFWplTG-jdEri3vxIJtwKJS-cdexUgVEl2q2QeUtONGl89RO988xW_bvS9vAAkavm1KKpyIWlNodIo-8PxiO6docG8Eujcc0_tKtJ4oqn26yKN2yu4qPxY3hFNaL8RJ8uJfzY6FEn9D_JCQoayLQqj1cOrGoSP52ljI4ZLxRRWaEqqwLJ4CUv8OSPW6zLSqSRFil9rd5dLGZ2SyMQM-oiSzHjdWFjFssPQusqJStmqbBKsyDjhcEu47VVy51MWGB1jQeo-eI11Md_vYGA5g)](https://mermaid.live/edit#pako:eNqNlNuK2zAQhl9lKlg2Cwlk0waK6QYSJxe52ZYc3BtDUeyxI7AlV5K3hGXfvSPFSZwTrC5E4vk8-uefkd9ZolJkATP4t0aZ4FTwXPMylkCr4tqKRFRcWliMgRtYoBEpSvtnfE2sZx5ZV8Zq5OVMWmF3t8C55-bG1KhvxVehi690bWyy5UJeE9HEERFqkQnKMbklZnJDTAPud42JBZ1vOoN-vwvPQ9oGw-HTPujWq7IIWuRbCyoj1QH8lAhWlAgGbV2dyPm4NxpR_QEZRD4aC-l0PoXOOd9KTSy9sQoD-K0FneLwzsGRhkOZxvJC6vP3_l4mCf7av9RaYHaU-qp0yQsgFTOpVVFS06BD_768AJ3VdYEXiMJWioWTNG_V4Co4I3yZCyKWIpf08n2dg28HS2m7J5N6FJA6i3rfbBjnGtEpPTfKe_s5dO9p-9mkd2jNxeM2erMEPxADV8LdCiJSFWplTG-jdEri3vxIJtwKJS-cdexUgVEl2q2QeUtONGl89RO988xW_bvS9vAAkavm1KKpyIWlNodIo-8PxiO6docG8Eujcc0_tKtJ4oqn26yKN2yu4qPxY3hFNaL8RJ8uJfzY6FEn9D_JCQoayLQqj1cOrGoSP52ljI4ZLxRRWaEqqwLJ4CUv8OSPW6zLSqSRFil9rd5dLGZ2SyMQM-oiSzHjdWFjFssPQusqJStmqbBKsyDjhcEu47VVy51MWGB1jQeo-eI11Md_vYGA5g)



## Secondary Use Cases

### Visa application sponsorship
See [#345](https://github.com/alan-turing-institute/trustworthy-id/issues/345)
Similar to Slack Access use case, the idea of an "employee" or individual having a dDID signed by their employer, which is essentially their employee ID (represents their digital identity as an employee of the company/org)

To sponsor a visa application, an employee needs to provide the Home Office with:
- Proof of employment (physically signed letter from employer)
- Proof of income (physically printed payslips, stamped and signed by employer)

If the Home Office and employer (and employee) have (d)DIDs, this process could be facilitated by the Trustchain as follows:
- The Home Offiice (Relying Party) verify employee's employment by resolving their dDID and checking that both employee and employer can be verified back to Trustchain root.
- Payslips can be signed by employer, sent securely (encrypted) to employee, who can then verify them and/or encrypt them and send them securely to the Home Office as proof of income. Home Office can decrypt and verify signature came from employer.

### Slack access for Turing guests
See [HackMD](https://hackmd.io/BOtcDYMMTzq7KeW1b4NiNA?view)

A user (possibly a guest from outside an organisation) wants to gain access to some software system used by the organisation.
For example, somebody leaves the Turing and wants to access the Slack workspace. Currently, this involves a frustrating process involving writing to IT to request an invitation, getting somebody from within the Turing to sponsor your request (via email or TopDesk) and provide additional details such as required access level + required channels, accepting the eventual invitation sent to your personal email and then navigating inevitable issues with Azure SSO caused by having multiple accounts.

**Proposed alternative solution:**

1. "REG member" wants to invite a guest to the Turing Slack workspace.
2. Guest (or former employee) provide their dDID (see clarifying notes below for discussion on how this is created)

Either:

3. a) REG member signs the guest's "application" (a document containing guest dDID and metadata outlining access required) by way of a sponsorship, and passes this to IT who can then mint a suitable VC which can be used by guest to access required software 

Or:

3. b) REG member has permission to mint VC for guest and does so. This permission could have been granted by IT and may have certain limitations too


**Notes/Questions:**

1. In Christina's case, we were discussing a Turing employee that was leaving, and could have had a dDID courtesy of their employment (although, this might not be the dDID that they choose to use...). If the guest is external, a new dDID may have to be created. This could be done by the Turing, or the guest could possibly bring their own.
2. Is the REG member granted permission to give access to guests, or do they sign a "sponsorship" for their guest and give this to IT, who then mint a new VC for the guest