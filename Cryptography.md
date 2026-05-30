**Cryptography**
- art and science of securing information
- converting it into unreadable format
- uses encryption and decryption techniques
- goals:
	- ensuring data confidentiality
	- preserving data integrity
	- authenticating identity of users and systems
	- supporting non-repudiation

**Security by obscurity**
- practice of relying on the secrecy of a system's design, algorithms as the main method of providing security
- assumes that if the internal workings remain unknown, the system will be protected from attacks
- weak strategy -> true security should not depend solely on keeping system details hidden
- Kerckhoff's principle: a cryptographic system should be designed to be secure, even if all its details, except for the key, are publicly known

**History of Cryptography**
- Scytale
	- tool used to perform a transposition cipher, consisting of a cylinder with a strip of parchment wound around it on which is written a message
	- The recipient uses a rod of the same diameter on which the parchment is wrapped to read the message
	![[Pasted image 20260517130625.png]]
- Casear cipher
	- type of substitution cipher in which each letter in the plaintext is replaced by a letter some fixed number of positions down the alphabet
	- ROT13
	![[Pasted image 20260517130645.png]]

**Frequency Analysis**
- study of the frequency of letters or groups of letters in a ciphertext

**Vigenére cipher**
- method of encrypting alphabetic text by using a series of different Caesar ciphers, based on the letters of a keyword
- it is a polyalphabetic substitution cipher
- can not be cracked with simple frequency analysis
![[Pasted image 20260517130715.png]]
- Kasiski: first to publish deciphering method
	- takes advantage of the fact that repeated words are, by chance, sometimes encrypted using the same key letters, leading to repeated groups in the ciphertext
	![[Pasted image 20260517130850.png]]

**Vernam Cipher**
- it is a polyalphabetic stream cipher
- the key length is the same size as the message
- a symmetrical stream cipher in which the plaintext is combined with a random or pseudorandom stream of data (the ”keystream”) of the same length, to generate the ciphertext, using the Boolean ”exclusive or” (XOR) function

**Perfect Secrecy**
- the encryption scheme is unbreakeble with unlimited time and computational power
![[Pasted image 20260517131218.png]]
- different random keys generate the same ciphertext
- observing only the ciphertext, there is no additional information about the plaintext
![[Pasted image 20260517131500.png]]

**OPT (One Time Pad)**
- Claude Shannon proved there is a perfect and unbreakable secrecy
- unbreakable if and only if:
	- plaintext and secret kex is of the same size
	- the secret key has been used only once
	- attacker has no information about the key
	- secret key has the same character set than the plaintext
	- the secret key is true random

**Primary Categories of Modern Cryptography**
- Symmetric Cryptography
	- uses a single shared key for both encryption and decryption
	- both parties musht have access to the same secret key
- Asymmetric Cryptography
	- public key for encryption
	- private key for decryption
	- public key can be openly distributed
- Hash Functions
	- do not use keys
	- they produce a fixed-length hash value from input data
	- one-way
	- commonly for data integrity and password storage
	![[Pasted image 20260517132148.png]]

**Symmetric-key encryption**
- can use either stream or block ciphers
- block ciphers
	- take a number of bits
	- encrypt them as a single unit, padding the plaintext so that it is a multiple of the block size
- stream ciphers
	- encrypt the digits or letters of a message one at a time

**[[Data Encyption Standard - DES]]**
- block size: 64 bits
- key size: 56 bits
- today considered as insecure

**Advanced Encryption Standard - AES**
- block size: 128 bits
- three different key lengths: 128, 192, 256 bits
- SubBytes step
	- each byte ai,j in the state array is replaced with a SubByte S(ai,j) using an 8-bit substitution box
	- This operation provides the non-linearity in the cipher
	![[Pasted image 20260517133134.png]]
	- ShiftRows step
		- operates on the rows of the state
		- it cyclically shifts the bytes in each row by a certain offset
		![[Pasted image 20260517133248.png]]
	- MixColumns step
		- the four bytes of each column of the state are combined using an invertible linear transformation
		- Together with ShiftRows, MixColumns provides diffusion in the cipher
		![[Pasted image 20260517133408.png|227]]

**Shannon's properties**
- **Confusion**: each binary digit (bit) of the ciphertext should depend on several parts of the key, obscuring the connections between the two
	- hides the relationship between the ciphertext and the key
- **Diffusion**: if we change a single bit of the plaintext, then (statistically) half of the bits in the ciphertext should change, and similarly, if we change one bit of the ciphertext, then approximately one half of the plaintext bits should change
	- hides the relationship between the ciphertext and the plain text
	![[Pasted image 20260517133812.png]]

**Public Key Cryptographiy**
- The key distribution problem
	![[Pasted image 20260517134035.png]]
	- [[Diffie-Hellman Key Exchange Protocol]]
- RSA algorithm
	- 4 steps: 
		- key generation
		- key distribution
		- encryption
		- decryption
	![[Pasted image 20260517134647.png]]
	