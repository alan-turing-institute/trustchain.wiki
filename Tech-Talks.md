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


# Public Key Cryptography

_Tech Talk, July 5th 2022_

_Trustworthy Digital Identity (REG) team_

<!-- Example here: https://hackmd.io/slide-example?both -->

---

# Programme:

## Part 1: Public Key Cryptography
## Part 2: Web Public Key Infrastructure
## Part 3: Trustchain

---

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