A gets PrivKey
B gets PubKey


A -&gt; m + PV(hash(m))
B &lt;- m' + Pub(PV(hash(m)))


Property used : public key can decrypt messages encrypted with private key
This property gives us authentication but not data integrity, which is useless.


To fix it, signature algorithms like DSS, ElGamal of ECDSA uses some encrypted digests to assure data integrity.

In the end, the signature algorithm provide non repudiation as with the authentication property given by the private/public key pair if the private key was used to encrypt.




If Pub(PV(hash(message))) == hash(m') then 


the received message has not been tempered with, neither has the encrypted hash and we have proof that A possesses the private key as only it could encrypt the hash of m in a way that decrypting it with public key returns a matching hash with the message.


else : one of the upper guaranties was not met. 


An widely used alternative approach to encrypting a hash is to use a hash function that takes a secret value (a key known only to the sender and the receiver) as an input parameter in addition to the message text. Such a function outputs a message authentication code that is a function of both the secret key and the message contents. The sender appends the calculated message authentication code to the plaintext message. The receiver recomputes the authentication code using the plaintext and the secret value and compares that recomputed code to the code received in the message. The most common approaches to generating these codes are called HMACs or keyed-hash message authentication codes.

HMACs can use any hash function of the sort described above, but they also include the key as part of the material to be hashed, so that a HMAC is a function of both the key and the input text. An approach to calculating HMACs has been standardized by NIST and takes the following form:

HMAC = H( (K⊕opad) || H( (K⊕ipad) || text )  )

H is the hash function, K is the key, and opad (output pad) and ipad (input pad) are well-known strings that are XORed (⊕) with the key. || represents concatenation.

This approach has been proved to be secure as long as the underlying hash function H has the appropriate collision-resistance properties outlined above. Note that the HMAC takes a hash function H that is not keyed, and turns it into a keyed hash by using the key (XORed with another string, ipad) as the first block to be fed into the hash function. The output of the keyed hash is then itself subjected to another keyed hash (again by XORing the key with a string and using that as the first block fed to the hash). The two passes of the keyed-hash function are important to the proof of security for this HMAC construction.