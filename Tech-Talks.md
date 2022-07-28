# Part 1: Public Key Cryptography

## Part 1: Public Key Cryptography

- One-way functions
- Elliptic curves
- Discrete Logarithm Problem
- Schnorr digital signature algorithm
- Integrated Encryption Scheme (IES)

---

## Applications of Public Key Cryptography

<img src="https://i.imgur.com/Cb43UAV.png"  width="700" height="400">

---

## Applications of Public Key Cryptography

<img src="https://i.imgur.com/PbgtCWQ.png"  width="700" height="400">

---

## Symmetric encryption/decryption

<img src="https://i.imgur.com/J3TGRDu.png"  width="640" height="260">

- Block ciphers based on substitution-permutation networks
- Secure and much more efficient that asymmetric methods
- No clever maths required
- Used extensively (e.g. AES) in hybrid cryptosystems
- Requires secure key sharing

<p style="font-size:40%;">Image from <a href="https://sectigo.com/resource-library/why-automotive-key-fob-encryption-hacks-are-making-headlines">https://sectigo.com/resource-library/why-automotive-key-fob-encryption-hacks-are-making-headlines</p>



---

## One-way functions

<img src="https://i.imgur.com/IJ7BCTs.png" width="550" height="220">
<p style="font-size:40%;">Image from An Introduction to Mathematical Cryptography by Hoffstein, Pipher, Silverman (2008)</p>

Examples:
<!-- .element: class="fragment" data-fragment-index="1" -->
- Cryptographic hash functions (no trapdoor)
- Prime factorisation: $f(p, q) = p \times q \, (\mbox{mod} \, N)$
- Elliptic curves: $f(k) = k \, G$
<!-- .element: class="fragment" data-fragment-index="1" -->

---

## Cryptographic hash functions
<img src="https://i.imgur.com/TthmtqB.png" width="680" height="180">

<span>

```
> echo -n 'Bitcoin rules!' | shasum -a 256
8109fafb32577c80ab59fa77dbea41d7bcb9bc4dc4bcf22c8b635b5ad7119c3e
> echo -n 'Bitcoin rulez!' | shasum -a 256
df4b574acf74ead4a783f7b8282a087d7b14b68c92e2e1541b6fa3c0d130b7dc
```

<!-- .element: class="fragment" data-fragment-index="1" -->

<p style="margin-bottom:1cm;">
    
 - Repetitive bitwise mixing and rotation operations
<!-- .element: class="fragment" data-fragment-index="2" -->
 - Resulting in a deterministic one-way function
<!-- .element: class="fragment" data-fragment-index="3" -->
 - No security proofs: reliance on "diffusion and confusion properties" 
<!-- .element: class="fragment" data-fragment-index="4" -->
 - Random Oracle model: uniform draws from $\{0, 1, ..., 2^{256} - 1\}$
<!-- .element: class="fragment" data-fragment-index="5" -->

---

## Aside: Modular arithmetic
<img src="https://i.imgur.com/J6fDOZJ.png" width="180" height="180">

$$ 5 + 9 \equiv 2 \, (\mbox{mod} \, 12) $$
<!-- .element: class="fragment" data-fragment-index="1" -->

$$ 5 - 7 \equiv 10 \, (\mbox{mod} \, 12) $$
<!-- .element: class="fragment" data-fragment-index="1" -->

$$ 9 \times 6 \equiv 6 \, (\mbox{mod} \, 12) $$
<!-- .element: class="fragment" data-fragment-index="2" -->

$$ 3 \, / \, 7 \equiv 9 \, (\mbox{mod} \, 12) $$
<!-- .element: class="fragment" data-fragment-index="2" -->

Or rather $3 \times 7^{-1} \equiv 3 \times 7 \, (\mbox{mod} \, 12)  \equiv 9 \, (\mbox{mod} \, 12)$
<!-- .element: class="fragment" data-fragment-index="3" -->

Note that $6^{-1}$ does not exist (as 6 is not coprime to 12).
<!-- .element: class="fragment" data-fragment-index="3" -->

---

## The story so far...

- We want to be able to encrypt/decrypt and create signatures
- Symmetric encryption is easy, but how to share the key?
- We need one-way functions *with some structure*

---

<!-- .slide: data-transition="none" -->

## Elliptic Curves

$y^2 = x^3 + ax + b$

![](https://i.imgur.com/uBzqPmQ.png)

Over the field of real numbers

<p style="margin-bottom:0.2cm;">

<p style="font-size:40%;">Images from <a href="https://blog.cloudflare.com/a-relatively-easy-to-understand-primer-on-elliptic-curve-cryptography/">https://blog.cloudflare.com/a-relatively-easy-to-understand-primer-on-elliptic-curve-cryptography/</p>

---

<!-- .slide: data-transition="none" -->

## Elliptic Curves

$y^2 = x^3 + ax + b$

![](https://i.imgur.com/O0llB0k.gif)

<p style="margin-bottom:0.6cm;">

Point "addition": $A \cdot B = C$

<!--

$C=(x_c, y_c)$ where $x_c = s^2 - x_a - x_b$ and $y_c = s(x_a - x_b) - y_a$
and $s = (y_b - y_a)/(x_b - x_a)$ is the slope.
-->

<p style="font-size:40%;">Images from <a href="https://blog.cloudflare.com/a-relatively-easy-to-understand-primer-on-elliptic-curve-cryptography/">https://blog.cloudflare.com/a-relatively-easy-to-understand-primer-on-elliptic-curve-cryptography/</p>

---

<!-- .slide: data-transition="none" -->

## Elliptic Curves

$y^2 = x^3 + ax + b$

<img src="https://i.imgur.com/ua69zFE.png" width="600" height="400">

Over the finite field $\mathbb{F}_p = \{0, 1, ..., p-1 \}$, where arithmetic is modulo $p$ 

<p style="font-size:40%;">Images from <a href="https://blog.cloudflare.com/a-relatively-easy-to-understand-primer-on-elliptic-curve-cryptography/">https://blog.cloudflare.com/a-relatively-easy-to-understand-primer-on-elliptic-curve-cryptography/</p>

<p style="margin-bottom:1cm;">


---

<!-- .slide: data-transition="none" -->

## Elliptic Curves

$y^2 = x^3 + ax + b$

<img src="https://i.imgur.com/sdowFwP.gif"  width="600" height="400">

Point "addition" still works: $A \cdot B = C$

<p style="font-size:40%;">Images from <a href="https://blog.cloudflare.com/a-relatively-easy-to-understand-primer-on-elliptic-curve-cryptography/">https://blog.cloudflare.com/a-relatively-easy-to-understand-primer-on-elliptic-curve-cryptography/</p>

<p style="margin-bottom:3cm;">

---

## Cyclic Group Construction


Point addition is *associative*: $(A \cdot B) \cdot C = A \cdot (B \cdot C)$
    
Add a "point at infinity" $I$ intersecting any vertical line
    
<span>
    
Pick a curve point $G$
<!-- .element: class="fragment" data-fragment-index="1" -->    

Define scalar "multiplication" $k \, G = G \cdot G \cdots G$ ($k$ times), for $k \in \mathbb{F}_p$.
<!-- .element: class="fragment" data-fragment-index="1" -->
    
</span>
    
<span>

Consider the set of points $\mathcal{G} = \{n \, G$ | $n \in \mathbb{F}_p \}$
<!-- .element: class="fragment" data-fragment-index="2" -->
    
This is a <mark class="red"> cyclic group </mark> generated by $G$ with identity element $I$
<!-- .element: class="fragment" data-fragment-index="2" -->
</span>

---

## Example: curve secp256k1

<p style="font-size:70%;"> Defined in <a href="http://www.secg.org/sec2-v2.pdf"> http://www.secg.org/sec2-v2.pdf</a> </p>

$a = 0, \; b = 7$
    
$y^2 = x^3 + 7$

<span>
    
$p = 2^{256} - 2^{32} - 2^9 - 2^8 - 2^7 - 2^6 - 2^4 - 1$
<!-- .element: class="fragment" data-fragment-index="1" -->

Finite field $\mathbb{F}_p = \{ 0, 1, ..., p - 1 \}$
<!-- .element: class="fragment" data-fragment-index="1" -->
</span>

<span>
    
<p style="font-size:85%;">
G = 02 79BE667E F9DCBBAC 55A06295 CE870B07 029BFCDB 2DCE28D9
59F2815B 16F81798
</p>
<!-- .element: class="fragment" data-fragment-index="2" -->
    
Generates cyclic group $\mathcal{G} = \{ n \, G \, | \, n \in \mathbb{F}_p \}$
<!-- .element: class="fragment" data-fragment-index="2" -->
</span>

<span>

In this case the curve has a [prime number of points](https://crypto.stackexchange.com/questions/93679/how-to-calculate-the-order-of-secp256k1)
<!-- .element: class="fragment" data-fragment-index="3" -->
    
By Lagrange's Theorem, the subgroup $\mathcal{G}$ has the same order:
<!-- .element: class="fragment" data-fragment-index="3" -->

<p style="font-size:85%;">
|G| = FFFFFFFF FFFFFFFF FFFFFFFF FFFFFFFE BAAEDCE6 AF48A03B BFD25E8C
D0364141
</p>
<!-- .element: class="fragment" data-fragment-index="3" -->
</span>

---

## Discrete Logarithm Problem

What was the point again?

<span>

For cryptography, we need a one-way function    
<!-- .element: class="fragment" data-fragment-index="1" -->
    
</span>
    
<span>
    
Scalar multiplication on the cyclic group $\mathcal{G}$ is ideal:
<!-- .element: class="fragment" data-fragment-index="2" -->
    
![](https://i.imgur.com/cSJAdqh.png)
<!-- .element: class="fragment" data-fragment-index="2" -->
</span>
    
<span>
    
Given the point $k \, G$, there is no known algorithm to find $k$ 
(except brute force)
<!-- .element: class="fragment" data-fragment-index="3" -->
</span>

We could regard $G \cdot G \cdots G$ as $G^k$ (rather than $k \, G$), hence discrete *logarithm*.
<!-- .element: class="fragment" data-fragment-index="4" -->

---

## Digital Signatures

<p style="font-size:70%;"> H/t <a href="https://popeller.io/schnorr-basics"> https://popeller.io/schnorr-basics</a> </p>

Ingredients:
    
|  |  |
|-----|-----|
| private key | $k$ |
| public key | $K = k \, G$ |
| message | $m$ |
| random nonce | $r$ |
| nonce commitment | $R = r \, G$ |
|  |  |
<p style="margin-bottom:1cm;">
  
- Lowercase $\Rightarrow$ scalar (in the finite field)
- Uppercase $\Rightarrow$ curve point

---

<!-- .slide: data-background="https://i.imgur.com/S9uYd5e.png"-->

## Schnorr Signature algorithm

<p style="font-size:70%;"> H/t <a href="https://popeller.io/schnorr-basics"> https://popeller.io/schnorr-basics</a> </p>

**Signer**:
- Computes the *challenge hash*: $h = H(m || R)$
- Computes $s = r + h \, k$
- The signature is the pair $(s, R)$

<span>

**Verifier**:
<!-- .element: class="fragment" data-fragment-index="1" -->
- Knows the public key, message & signature
- Computes the challenge hash $h$
- Checks that $s \, G = R + h \, K$
<!-- .element: class="fragment" data-fragment-index="1" -->

</span>

<span>

Conclusion: either the signer knows $k$ and $r$, or they solved the DLP!
<!-- .element: class="fragment" data-fragment-index="2" -->

</span>

---

<!-- .slide: data-background="https://i.imgur.com/S9uYd5e.png"-->
    
## Schnorr Signature algorithm

<p style="font-size:70%;"> H/t <a href="https://popeller.io/schnorr-basics"> https://popeller.io/schnorr-basics</a> </p>

- **Why do we need the (secret) random number $r$?**

Otherwise the signature equation $s = r + h \, k$ could be solved for the secret $k$
<!-- .element: class="fragment" data-fragment-index="1" -->

- **Why must $r$ only be used once (with any given $k$)?**
<!-- .element: class="fragment" data-fragment-index="2" -->

Otherwise we'd have two equations & two unknowns:
    $s = r + h \, k$
    $s^\prime = r + h^\prime k$
<!-- .element: class="fragment" data-fragment-index="3" -->

- **Why is $R$ in the challenge hash?**
<!-- .element: class="fragment" data-fragment-index="4" -->

If instead $h = H(m)$, we could pick *any* $s$ and compute $R = s \, G - h \, K$
to get a valid signature $(s, R)$
<!-- .element: class="fragment" data-fragment-index="5" -->

---

## Integrated Encryption Scheme (IES)

Hybrid encryption scheme:
- convenience of public key cryptography
- efficiency of symmetric key encryption

Secret key sharing is easy:
<!-- .element: class="fragment" data-fragment-index="1" -->
- Alice has private key $a$ and public key $A = a \, G$
- Bob has private key $b$ and public key $B = b \, G$
- They have the private (session) key:
$$a \, B = a \, (b \, G) = b \, (a \, G) = b \, A$$
<!-- .element: class="fragment" data-fragment-index="1" -->


---

# Part 2: Web Public Key Infrastructure
## Recap: encryption/decryption

<img src="https://i.imgur.com/Cb43UAV.png"  width="700" height="400">

Allows messages to be passed between Alice and Bob privately without E(a)ve(sdropping)

---

## Recap: digital signatures

<img src="https://i.imgur.com/PbgtCWQ.png"  width="700" height="400">

Allows messages to be passed between Alice and Bob without tampering by Eve

---

## Recap: hash functions

<img src="https://i.imgur.com/TthmtqB.png" width="680" height="180">

<span>

Allows messages of any length to be cryptographically compressed into digests that have tiny probabilities of being manufactured with other data

---

## Problem setting

<img src="https://i.imgur.com/iJ3vkCy.png" width="680">    


- Given we have digital signatures and encryption, how can entities who have not met trustfully communicate over channels using these tools?




---

## Web Public Key Infrastructure


<img src="https://i.imgur.com/eYePcvb.png" width="600">
    
- Web Public Key Infrastructure is one way to bind of identity to cryptographic keys

- It uses a combination of hashing and digital signatures of public keys to produce **digitial certificates** with the **third party vouching for the key**



---

## Who makes the certificates

<!-- .slide: style="font-size: 24px;" -->
<img src="https://i.imgur.com/WBgjUB2.png" width="300">

- Certificate Authorities (CAs) are responsible for signing keys to certify identity, there are many hundreds of them
    
- Some major ones: DigiCert, Globalsign, Let’s Encrypt, Amazon, Google, ...
    
- Their certificates are ready installed in your browser (there are well over 100 in Mozilla Firefox/Chrome/etc). Therefore your browser maker (e.g. Mozilla, Google, Apple, Microsoft, etc) assumes this trust for you
    

---

## How do certificate authorities check identity

- Three different degrees of checking:
    
    - **Domain validation**: checking the key owner controls the domain they claim
    
    - **Organization validation**: they check with third-party records and sources the organization is legitimate
    
    - **Extended validation**: they spend even longer doing the organization check
    
- There's no field on a certificate saying which of these were performed

---

## What do certificates look like: Certificate standard X.509

    
![x509](https://media.geeksforgeeks.org/wp-content/uploads/20220303131123/X509AuthenticationServiceCertificate.jpg)

<p style="font-size:40%;">Image from: <a href="https://www.geeksforgeeks.org/x-509-authentication-service/">https://www.geeksforgeeks.org/x-509-authentication-service/</p>

<p style="margin-bottom:3cm;">



---

## Certificate chains

![certificate_authority_chain](https://i.imgur.com/cqYzRVU.jpg)

<p style="font-size:40%;">Image from: <a href="https://knowledge.digicert.com/solution/SO16297.html">https://knowledge.digicert.com/solution/SO16297.html</p>

<p style="margin-bottom:3cm;">


---

## The certificate chain securing this talk!
    
- Click on the :lock: in your browser address bar and `View Certificate`

---

## (Recent) secure network protocols

<img src="https://i.imgur.com/T7ev2rQ.png" width="400">

<p style="font-size:40%;">Image from: https://en.wikipedia.org/wiki/Transport_Layer_Security</p>

<p style="font-size:40%;">

- TLS is the most widely used secure network protocol using this model
    
- Ancestors date back to the 1980s through various incarnations
    
- Updates to protocols over time have been in response to weaknesses, but general process remains similar
    
- E.g. POODLE ("Padding Oracle On Downgraded Legacy Encryption") vulnerability affecting SSL 3.0
</p>

---

## Concrete example: TLS with a customer, bank and certificate authority

- A customer of a bank wants to go to it's website access their account securely.   

- How does it exactly work?

<img src="https://www.f5.com/content/dam/f5-labs-v2/article/articles/edu/20210715_what_is_mtls/digital_certificate_trust_for_tls_https.png"  height="300">

<p style="font-size:40%;">Image from: <a href="https://www.f5.com/content/dam/f5-labs-v2/article/articles/edu/20210715_what_is_mtls/digital_certificate_trust_for_tls_https.png">https://www.f5.com/content/dam/f5-labs-v2/article/articles/edu/20210715_what_is_mtls/digital_certificate_trust_for_tls_https.png</p>

<p style="margin-bottom:3cm;">

---

## TLS: validating

[![](https://mermaid.ink/img/pako:eNp9k0FvwjAMhf-KyYVNK-xeTUwbmzTOXHsxiaFR24SlCSxC_Pc5LQgG1XKoIsV53_NzehDSKhK5aOk7kJH0oXHjsCkM8Nqi81rqLRoP89B625C7P3lHUw3UE-_XWqIneAu-tE772JelC5PZ7GmwJIcvcgS6hSbCNqxqLaGimA0LZi8r9zyTaCDaAK3eGND-tccMXmDuJPFzWAZHGSxA0Vob7amOnVZl7D6JjdmEL6kzOzoJniJI3nuNOYMXUOKO0hUHskeSunL--qfpyVnkbKBM3SbzG3uL-SejW_Adbrj5IQOr4DmzcQtYO0IVQZtec-XsviU36mJ5QKOg5Gj2NtSqM-wdK3FGPCr6kSWaDQGauMc4nU4f7yO7gOclyaqbFnr2ANZ08bCHSx_QYWHtbDPcTHoiO6y16knX3_MSmWBeg1rxCz-ks0LwTBsqRM5bnjyG2heiMEcuDVvFgE-lvXUiX2PdUiYweLuMRoqc26Vz0ekvOVUdfwHxNB5L)](https://mermaid.live/edit#pako:eNp9k0FvwjAMhf-KyYVNK-xeTUwbmzTOXHsxiaFR24SlCSxC_Pc5LQgG1XKoIsV53_NzehDSKhK5aOk7kJH0oXHjsCkM8Nqi81rqLRoP89B625C7P3lHUw3UE-_XWqIneAu-tE772JelC5PZ7GmwJIcvcgS6hSbCNqxqLaGimA0LZi8r9zyTaCDaAK3eGND-tccMXmDuJPFzWAZHGSxA0Vob7amOnVZl7D6JjdmEL6kzOzoJniJI3nuNOYMXUOKO0hUHskeSunL--qfpyVnkbKBM3SbzG3uL-SejW_Adbrj5IQOr4DmzcQtYO0IVQZtec-XsviU36mJ5QKOg5Gj2NtSqM-wdK3FGPCr6kSWaDQGauMc4nU4f7yO7gOclyaqbFnr2ANZ08bCHSx_QYWHtbDPcTHoiO6y16knX3_MSmWBeg1rxCz-ks0LwTBsqRM5bnjyG2heiMEcuDVvFgE-lvXUiX2PdUiYweLuMRoqc26Vz0ekvOVUdfwHxNB5L)
    

---

## TLS: exchanging data (symmetric key)
    
- An example of _emphemeral Diffie-Hellman_

[![](https://mermaid.ink/img/pako:eNqtksFuwjAQRH9l60tAwA9EKoeWVr1z9cXEC7FI7HR33SpC_HsdElog9NT6aM08zc7uQRXBosoV43tEX-DKmR2ZWntI7zmyhBppsVzOnozf56DVG1ZVeNAK1qUhZMiKyqEXIONtqDNgIed3vb_zJO_izPn2w8YU-0sII30g3YWMQwwmA1lDWBuW5GQsCCWDSY8YCBC2sGkFeQppOGobQQufTkpoQyTYY3sdtOev8CTlO_xRpJ_RbouYjaaajYHw2KmYXfBdmuwqTp_mH7n39vnqvOMy1bJDkVNlfTHddiY3pV0Qp79v-G9E7dVcJVJtnE13eeh-tZISa9Sqw1vcmliJVtofkzQ21gi-WCeBVL41FeNcmShh3fpC5UIRz6LhtgfV8QvgQwNP)](https://mermaid.live/edit#pako:eNqtksFuwjAQRH9l60tAwA9EKoeWVr1z9cXEC7FI7HR33SpC_HsdElog9NT6aM08zc7uQRXBosoV43tEX-DKmR2ZWntI7zmyhBppsVzOnozf56DVG1ZVeNAK1qUhZMiKyqEXIONtqDNgIed3vb_zJO_izPn2w8YU-0sII30g3YWMQwwmA1lDWBuW5GQsCCWDSY8YCBC2sGkFeQppOGobQQufTkpoQyTYY3sdtOev8CTlO_xRpJ_RbouYjaaajYHw2KmYXfBdmuwqTp_mH7n39vnqvOMy1bJDkVNlfTHddiY3pV0Qp79v-G9E7dVcJVJtnE13eeh-tZISa9Sqw1vcmliJVtofkzQ21gi-WCeBVL41FeNcmShh3fpC5UIRz6LhtgfV8QvgQwNP)
    


---

## Problems with Web PKI

- Some specific problems were highlighted by "the Internet Architecture Board" in [2016](https://datatracker.ietf.org/doc/html/draft-iab-web-pki-problems-01.txt):

    - Weak Cryptographic/Short Public Keys

    - Certificate Status Checking
    
    - Lack of automation for Server Administrators

    - Surprising Certificates (relates to "man-in-the-middle" attacks)



---

## Weak Cryptographic Keys, Status Checking and Automation
  
- Many short keys exist in CAs (e.g. 1024-bit RSA and SHA-1, back in 2016)

- Continuous problem as cryptographic keys get weaker over time with improved analysis methods
 
- No guarantees of updates being made when they are needed and were often found to be not

---

## Certificate Status Checking
  

- Boils down to checking whether a certificate is currently valid

- No guarantees of when/if your browser will do this
    

---

## Lack of automation for Server Administrators
  
    
- Arduous process of engagement with certificate authority means system admin do not always have the resource to do this

- Attempts at interoperable automation have not been successful in the past


---

## Surprising Certificates (relates to "man-in-the-middle" attacks)

- An issued certificate exists for a subject (e.g. a bank) that was not requested by the bank

- The issue for the user - how can they distinguish the two certificates from CAs they trust with different keys?

- Verifiable timestamping can help with recent optional extensions with Signature Certificate Timestamp (SCT) fields

- However, if only one is available and it is a spurious one, the client will proceed to trust it


---

## Example "man-in-the-middle" attack (see surprise certificates)


[![](https://mermaid.ink/img/pako:eNq1UztvwjAQ_itXLwwNrcoYVVR9qp1Zsxj7IFYSO7XPrSzEf6-dEAgFpC71ZPk-fS-dN0wYiSxnDj89aoEviq8tbwoN8bTckhKq5Zrg2TsyDdrTyRuvEJ64rq5OZ-n5DBfG-0oJTgiPnkpjFQW4-ytw1gMT93Q-v77AlsM7WgTloAnQ-mWtBFQYsvOk2f3S3s4F1xCMB6fWGhQ99EIXBKL2NHnIYeEtZvABEldKK8I6dGyVNt-JbhJtUHnU0aGzywlm_51glhIcnBxyUKl0NXLeMXcgWHoCqaSeEIgSRQWtNS3aOuyCDWuSYo2pn6OvDyj5FyZeC6J3hHIU7OFMN9OBcHBXpkpSwrX5LdlVuYfvaSZupJHaPGjDMhx10wUdFZSBM9AoR5FL16EvxgGv6yhv5E1vYDgsY1G54UrGD7VJs4LF9hosWB6vcTu4r6lghd5GqG9llHyVioxl-YrXDjPGPZlF0ILlZD0OoN2n3KG2P_FyQZg)](https://mermaid.live/edit#pako:eNq1UztvwjAQ_itXLwwNrcoYVVR9qp1Zsxj7IFYSO7XPrSzEf6-dEAgFpC71ZPk-fS-dN0wYiSxnDj89aoEviq8tbwoN8bTckhKq5Zrg2TsyDdrTyRuvEJ64rq5OZ-n5DBfG-0oJTgiPnkpjFQW4-ytw1gMT93Q-v77AlsM7WgTloAnQ-mWtBFQYsvOk2f3S3s4F1xCMB6fWGhQ99EIXBKL2NHnIYeEtZvABEldKK8I6dGyVNt-JbhJtUHnU0aGzywlm_51glhIcnBxyUKl0NXLeMXcgWHoCqaSeEIgSRQWtNS3aOuyCDWuSYo2pn6OvDyj5FyZeC6J3hHIU7OFMN9OBcHBXpkpSwrX5LdlVuYfvaSZupJHaPGjDMhx10wUdFZSBM9AoR5FL16EvxgGv6yhv5E1vYDgsY1G54UrGD7VJs4LF9hosWB6vcTu4r6lghd5GqG9llHyVioxl-YrXDjPGPZlF0ILlZD0OoN2n3KG2P_FyQZg)

- _Key point_: Trust is placed in certificate authorities to correctly associate keys with entities real identity and there is no enforced hierarchy of trust among multiple certificates


---

## Summary: Certificate authorities as a Centralized Trust Infrastructure

- Certificate authorities are a **centralized trust infrastructure**

- Trust is placed by in them to correctly vouch for identity

- The model is flawed due to its centralization; a point of failure lies within a third party

- It relies on CAs being infallible (but they are...)

---

## Interlude: Trustchain solves!

- Trustchain aims to solve some of these problems with its key infrastructure (though not be replacing the Web PKI!):
    
    - No third party CAs as decentralized
    
    - Streamlined processes of revocation and rotation
    
    - Accessible and verfiable timestamped data (IPFS and Bitcoin)
    
    - Open software
    
    - Automation in reference client

_But more on this next time!_

---



## Web Public Key Infrastructure: when it goes wrong!


### Example: KLAYswap 

On Thursday, February 3, 2022, attackers stole ~$1.9 Mio. from users of the Korean cryptocurrency exchange **KLAYswap**. 
    The attack did not target KLAYswap itself, but exploited the **trust** that the WebPKI places in the internet routing infrastructure.    

---




## What happened? 
  
![https://freedom-to-tinker.com/2022/03/09/attackers-exploit-fundamental-flaw-in-the-webs-security-to-steal-2-million-in-cryptocurrency/](https://lh3.googleusercontent.com/ybHdcAid-ro52lJ6PlISggO8jedHEzjKA1jsfg1VZGlxrAmVQr5-vhOly7TbKGYz4lCIC0KQIWWjdBRqpivFkeANQpxbXFYgX-n7_6Kh55AcPSlZg9E8XrsCcs3_uhjpOPiBF-9k)
   
    Attackers didn't target KLAYswap directly, but the instant messaging platform **KakaoTalk**.
    
<p style="font-size:40%;">Image from: <a href="https://freedom-to-tinker.com/2022/03/09/attackers-exploit-fundamental-flaw-in-the-webs-security-to-steal-2-million-in-cryptocurrency/">https://freedom-to-tinker.com/2022/03/09/attackers-exploit-fundamental-flaw-in-the-webs-security-to-steal-2-million-in-cryptocurrency/</p>

<p style="margin-bottom:3cm;">
    

---




## What happened? 

![https://freedom-to-tinker.com/2022/03/09/attackers-exploit-fundamental-flaw-in-the-webs-security-to-steal-2-million-in-cryptocurrency/](https://lh6.googleusercontent.com/6odwkvWBvsZWwmxswCLwM7Twc8rsYg4MKnnT-WKjk_vi77qFNmhpMEgfrEZ2hiByeRGUo_WfZt8fpK7JlI2FSDbulqEgjKcpXhYpoiatT2aFq97ly0NJ99-smWI-7ctQHHtIUTTe)

The attackers used a **Border Gateway Protocol** (BGP) hijack.
 
<p style="font-size:40%;">Image from: <a href="https://freedom-to-tinker.com/2022/03/09/attackers-exploit-fundamental-flaw-in-the-webs-security-to-steal-2-million-in-cryptocurrency/">https://freedom-to-tinker.com/2022/03/09/attackers-exploit-fundamental-flaw-in-the-webs-security-to-steal-2-million-in-cryptocurrency/</p>

<p style="margin-bottom:3cm;">
   

---





 ## Border Gateway Protocol

 
The internet is a network of network, with tens of thousands **autonomous systems** (AS), each of which controls a block of IP addresses.


![](https://i.imgur.com/Cp7QH2c.png)


The **BGP** is responsible for directing data packets on the fastest route to their destination. 
    
   

---




## BGP hijack

 
![](https://i.imgur.com/w8hU8mJ.png)

---




## BGP hijack to obtain certificate

![](https://lh4.googleusercontent.com/M_Qqfn-UUhToT3u1qgEyPIkEbxXGNiFcG6isdILaD5Hci-9eb4N1B8AOZDHQ9xvStE4BzFHmxVFUJBxWbyS6c5T30rTfEdirX9b-uFwYLGcHK9x2pTrrvmagPCy0IoYJD_weWFg0)

<p style="font-size:40%;">Image from: <a href="https://freedom-to-tinker.com/2022/03/09/attackers-exploit-fundamental-flaw-in-the-webs-security-to-steal-2-million-in-cryptocurrency/">https://freedom-to-tinker.com/2022/03/09/attackers-exploit-fundamental-flaw-in-the-webs-security-to-steal-2-million-in-cryptocurrency/</p>

<p style="margin-bottom:3cm;">
   

---

## Questions

---



# Part 3: Trustchain