# Fundamental Concepts

> Cryptography is where security engineering meets mathematics. - Ross Anderson

One of the most important aspects to cryptography is understanding fundamental concepts. The word cryptography comes from the words **CRYPTO** and **GRAPHY**, which roughly translates to a _SECRET WRITING_.

The process of making text secret is called **ENCRYPTION**, and the reverse process is called **DECRYPTION**.

The Input to an encryption process is commonly called the **PLAIN TEXT** and the output is called **CYPHER TEXT**.

In order to make an information secret, we use a **CIPHER**, an algorithm that converts PLAIN TEXT into CYPHER TEXT. 

It is a  bunch of mathematical functions. It's not important to understand the math at this time. We well get into more details in later courses.

**Cryptography** refers to the science and art of **designing** ciphers.  
**Cryptanalysis** refers to the science and art of **breaking** ciphers.  
And **Cryptology**, shortened **Crypto** refers to study of both.

There is an ongoing race between cryptographers who design increasingly complex ciphers and the cryptanalysts who attempt to crack them.

We want to send a secret message to someone maintaining _Confidentiality_ and _Integrity_ of that message. 

It means no one else should be able to understand that secret massage and no one should be able to change it and send it changed.

## Classical Cryptography

Classical Cryptography methods are: Substitution (Monoalphabetic and Polyalphabetic), Transposition and Steganography.

First well know cipher was used by Julius Caesar around 58 BC. It is now referred to as a **Caesar Cipher**. Caesar shifted each letter in his military commands in order to make them appear meaningless should the enemy intercept them.

It is one of the simplest and most widely known encryption techniques where each letter in the plaintext is replaced by a letter some fixed number of positions down the alphabet.

We can represent the transformation by aligning two alphabets. The cipher alphabet is the plain alphabet rotated left or right by some number of positions. For instance, here is a Caesar cipher using a left rotation of three places:

`A B C D E F G H I J K L M N O P Q R S T U V W X Y Z : Plain`  
`X Y Z A B C D E F G H I J K L M N O P Q R S T U V W : Cypher`

When encrypting, we can look up each letter of the message in the plain line and write down corresponding letter from a cipher line.

`I JUST LOVE SECURITY : Plaintext`  
`F GRPQ ILSD PBZROFQV : Ciphertext`

The Caesar Cipher is one example of a larger class of techniques (cryptographic method) called **SUBSTITUTION CIPHERS**. In fact it is _Monoaplhabetic_ Substitution Cipher.

We learn from Suetonius that Julius Caesar enciphered his dispatches by writing 'D' for 'A', 'E' for 'B' and so on.
When Augustus Caesar ascended the throne, he changed the imperial cipher system so that 'C' was now written for 'A', 'D' for 'B' and so on. In modern terminology, we would say that he **changed the key** from 'D' to 'C'.

Can you guess what message is the following Cipher Text hiding?

`hjrzxcv pi hdbtiwxcv xh iwt uxghi hite idlpgsh qtxcv hdgip vdds pi hdbtiwxcv`

You can use [Cryptii](https://cryptii.com/caesar-cipher) to help you with solving this. Or just use a paper and a pen.

Big drawback of substitution ciphers is that letter frequencies are preserved. In English the most common letters are 'E', 'T', 'A', 'I', 'O', 'N', 'S', 'H', 'R', 'D', 'L', 'U' in that order. A skilled cryptanalyst can work backwards from this kind of statistics to figure out the message.

[![Adventure Time Ice King Patterns](https://img.youtube.com/vi/QpXpWyiWz2o/0.jpg)](https://www.youtube.com/watch?v=QpXpWyiWz2o)

A _Polyalphabetic_ Substitution Cipher is any cipher based on substitution, using multiple substitution alphabets. The **Vigenère Cipher** is probably the best-known example, though it is a simplified special case.

Vigenère Cipher uses a series of interwoven Caesar ciphers, based on the letters of a keyword.
First a Vigenère table or Tabula Recta is made:

![Tabula Recta](https://upload.wikimedia.org/wikipedia/commons/thumb/9/9a/Vigen%C3%A8re_square_shading.svg/320px-Vigen%C3%A8re_square_shading.svg.png)

Now, if we want to encrypt message "I JUST LOVE SECURITY" using Key Word "SPECTRE", we then repeat the key for the duration of the message:

`IJUSTLOVESECURITY : Plaintext`  
`SPECTRESPECTRESPE : Key Word`

And then look at the table. Each Row starts with a key letter. First letter of our key is `S` so we are looking at "S" Row. Then we search for the column with the letter of plain text. In our case it is `I`, giving us first letter of our cipher text - `A`. Following the same steps we get:

`AYYUMCSNTWGVLVAIC : Cyphertext`


Second method of encryption is **TRANSPOSITION CIPHER** which aims to disguise a message by changing the positions of its letters. Mathematically we are using permutations.

One example is **COLUMNAR TRANSPOSITION CIPHER**, where we could cipher message: 

`ALL YOUR BASESES ARE BASES ARE BELONG TO US`

By entering all letters into a table with 6 columns, filling remaining blank spaces with random letters,

`1 2 3 4 5 6`  
`A L L Y O U`  
`R B A S E S`  
`A R E B E L`  
`O N G T O U`  
`S X Y Z A B`


and then read columns top down to get a Cipher Text.

`ARAOS LBRNX LAEGY USBTZ USLUB`

We can also change order in which we read columns. Let's say we are using key `SAFELY` and then assign all characters of a key number of order in which they appear in the alphabet. 

`S A F E L Y`  
`5 1 3 2 4 6`

Then our table will look like:

`5 1 3 2 4 6`   
`A L L Y O U`  
`R B A S E S`  
`A R E B E L`  
`O N G T O U`  
`S X Y Z A B`

So our Cipher Text using key `SAFELY` is:

`LBRNX YSBTZ LAEGY OEEOA ARAOS USLUB`

We will also mention **STEGANOGRAPHY**, another method of cryptography. 

Steganography is the practice of concealing a secret message within another insignificant looking message, with the hope it will go unnoticed.

The first recorded use of Steganography takes us back to Ancient Greeks who used to shave the heads of slaves, marking the message onto their scalp and then let their hair regrow before sending them to deliver message.

This is weak form of cryptography, as the secret message is not enciphered.

## Modern Cryptography

We can divide Modern Cryptography into 2 categories - **Symmetric Key Cryptography** and **Public Key Cryptography**.

But first, let's talk about **Hashing** and **Cryptographic Hash Functions**.

## Hashing

A **Cryptographic Hash Function** is a special class of hash function that has certain properties which make it suitable for use in Cryptography.

We want to make our message secret, so we need to do some processing to hide it. 
When the message is processed by an algorithm it gets encrypted and we get the Cipher Text. 
Important part is we want to be able to be able to decrypt it.
This provides _Confidentiality_.

If Alice sends encrypted message to Bob, and if Bob is in possession of _correct algorithm_ and _correct key_, he is able to decrypt it and read it.

<- IMAGE HERE ->

What we also want is to be able to maintain _Integrity_.

We have another algorithm. The one that goes only **one-way**. It can encrypt but **not decrypt**. 

<- IMAGE HERE ->

Result of such process is called **MESSAGE DIGEST** or simply **HASH** and we call such process **HASHING**.

**Hashing Algorithms** or **Hash Functions** are mathematical algorithm that map data of arbitrary size to a hash of a fixed size.

Again, Hash can’t be used in reverse to discover Plain Text.

If we send both Plain Text and Hash, other side can compare them using same algorithm as we did to check if the message is changed. This concept provides _Integrity_. 

We want to apply **both** _Confidentiality_ and _Integrity_.

Alice has a message which she Hashed and got Hash. She can now send both Plain Text Message and Hash to Bob.

Bob can now run same algorithm on received Plain Text Message and get Hash of it. Then, Bob can compare computed Hash with the one he got from Alice.

If they match, then message hasn't been changed. And if they don't match, then someone has changed message and it should be considered invalid.

<- IMAGE HERE ->

Change in Plain Text Message results in a Hash change.

Let's try it on example. Navigate to [Learn Cryptography MD5 Hash Calculator](https://learncryptography.com/hash-functions/tools).

Now generate MD5 Hash for following message:

`I love learning about security!`

As a result we get `bb667ca83a0a0bbf0c99e2ed80b69c87` Hash.

If we change a message just a little bit:

`I love learning about Security!`

We get entirely different Hash - `7536123b11a6d233e48666cad6cf33ef`.

But if we generate MD5 Hash for original message, we again get same Hash as first time - `bb667ca83a0a0bbf0c99e2ed80b69c87`.

What if if use longer message?

`I really love learning about software security. This message is lot longer than previous one to show we will still get same size of a message digest.`

Our result is - `cfdb177eeb8ffaf3468026ee539e3bb9` and we notice it is the same length as previous ones we've got.

They are always the same size. No matter how long is the message, using same algorithm will always give us same size Hash.

Also, for every different input we've sent, we’ve got different Hash.

Ideally, for every input we should get different Hash. Although this is not entirely possible considering number of possible inputs. When we get same Hash for two different input values we say there has been a collision. 

You can read more about collisions [here](https://learncryptography.com/hash-functions/hash-collision-attack).

### Hashing Algorithms
#### MD5

We've already used MD5. MD stands for Message Digest Algorithm. MD5 was designed by Ronald Rivest in 1991 to replace an earlier hash function MD4.

MD5 is 128bit hash, meaning Message Digest is 128 bits long, which is 32 hexadecimal digits. And if you count characters in Hash we've got before - `bb667ca83a0a0bbf0c99e2ed80b69c87`, you'll see the number is indeed 32. (if not sure how number of hexadecimal digits is calculated, learn [here](https://stackoverflow.com/questions/6317276/md5-is-128-bits-but-why-is-it-32-characters/41618070#41618070).)

Although MD5 was initially designed to be used as a cryptographic hash function, it has been found to suffer from extensive vulnerabilities. It can still be used as a checksum to verify data integrity, but only against unintentional corruption, due to it's speed.

One basic requirement of any cryptographic hash function is that it should be computationally infeasible to find two non-identical messages which hash to the same value. MD5 fails this requirement catastrophically; such collisions can be found in seconds on an ordinary home computer.

An algorithm is good as long until it becomes vulnerable and this will happen to every algorithm over time.

More on [wiki](https://en.wikipedia.org/wiki/MD5).

#### SHA-1

SHA stands for Secure Hash Algorithm. The original specification of the algorithm was published in 1993 under the title Secure Hash Standard.

SHA-1 produces 160 bit hash (40 hexadecimal digits). It is commonly used, but considered insecure against well-trained, well-funded opponents. Rally good attackers could possibly crack SHA-1.

SHA-1 hasn’t been considered secure since 2005, and since 2010 many organizations recommended it’s replacement by SHA-2 or SHA-3

More on [wiki](https://en.wikipedia.org/wiki/SHA-1).

#### SHA-2

SHA-2 (Secure Hash Algorithm 2) is a set of cryptographic hash functions designed by the United States National Security Agency (NSA).

SHA-2 includes significant changes from its predecessor, SHA-1. The SHA-2 family consists of six hash functions with digests (hash values) that are 224, 256, 384 or 512 bits: SHA-224, SHA-256, SHA-384, SHA-512, SHA-512/224, SHA-512/256.

SHA-256 and SHA-512, and, to a lesser degree, SHA-224 and SHA-384 are prone to length extension attacks, rendering it insecure for some applications. It is thus generally recommended to switch to SHA-3 for 512-bit hashes and to use SHA-512/224 and SHA-512/256 instead of SHA-224 and SHA-256. Read more on this [here](https://en.wikipedia.org/wiki/Length_extension_attack).

More on [wiki](https://en.wikipedia.org/wiki/SHA-2).

#### SHA-3

SHA-3 (Secure Hash Algorithm 3) is the latest member of the Secure Hash Algorithm family of standards, released by NIST on August 5, 2015.[4][5] Although part of the same series of standards, SHA-3 is internally quite different from the MD5-like structure of SHA-1 and SHA-2.

NIST does not currently plan to withdraw SHA-2 or remove it from the revised Secure Hash Standard. The purpose of SHA-3 is that it can be directly substituted for SHA-2 in current applications if necessary, and to significantly improve the robustness of NIST's overall hash algorithm toolkit.

More on [wiki](https://en.wikipedia.org/wiki/SHA-3).

When we use different algorithms on a same message we can see length is different.
If we are doing hashing a lot, it can create performance and bandwidth issue.

Plain Text - `Something weird might just be something familiar viewed from a different angle.` (As stated by Marceline's mom)

MD5 - `14fc6cd82b8cda5f8a916b9d72b61afe`  
SHA1 - `12526ed3f873f920850b5978130ab771b9031327`  
SHA256 - `73298aef3b93a50aef1a5f5bff61fa3507f66339152c4da1bf01a0577868ddc6`  
SHA384 - `51d07fb9149c03442a1d96cad88e587b5a085fa2d5001092ebc7e2692d91f2b676ebd048e0461cab9d6a26bad0e824fd`  
SHA512 - `2328acd43febde056621378f1e7c6d7474bfcd730cfd916f52e0b71b3bfac09610f0cb1e45a85ba5df5fcdc478c614d5a94bd62e9442a0f38dba02bbd8d0334a`  

## Salting

Salting is a process of improving a hash to make it more difficult for attackers to crack.
A Salt is random data that is used as an additional input.

Let's say we have an application where you need to enter password to sign in. 
If we want to break into someones account we can use _Brute Force Attack_.

Now, let's say an attacker already got access to our database, and we saved all user's passwords into database.
If we stored all passwords in plain text then attacker already knows all users' passwords. Fortunately, usually passwords aren't saved in database in plain text. They are hashed and then hashed values are saved in database.

Here, attacker could use _Rainbow Attack_.

Rainbow Attack is similar to Brute Force Attack. We can think of Rainbow Table as a large dictionary with pre-calculated  hashes and the passwords from which they are calculated. We call those Pre-calculated Hashes Rainbow Table.

< IMAGE HERE - brute and rainbow >

Attackers can make such tables or simply download them from internet. Also, there is plethora of tools that can convert Password Table into a Rainbow Table and then check for Hashes we searched for.

Example. We have a password `password`. And we used some hashing algorithm (let's use MD5 here) to create Hash for that password. If an attacker has table with commonly used passwords, he can make Rainbow Table with hashes for those passwords.

`5f4dcc3b5aa765d61d8327deb882cf99` - password  
`21232f297a57a5a743894a0e4a801fc3` - admin  
`b5c0b187fe309af0f4d35982fd961d7e` - love  
`a4757d7419ff3b48e92e90596f0e7548` - god  
`dee40628f0e92b4b2e4d2b428c6bb430` - catsarelovecatsarelife  
...


When attacker obtained hash of our password, he can use the Rainbow Table to search for the same hash. In our case `5f4dcc3b5aa765d61d8327deb882cf99`

When found, attacker checks plain text value corresponding to that hash. And now attacker knows our password.

Now, let's add salt to that. We will use `i.love.salt` for our salt. 
The has value is no longer calculated from only password, rather from value made up from both password and salt together - `passwordi.love.salt`.

This provides some protection for those people who use common words as their password. However, if someone learns of the salt value we use, then they just add it to the end or start of each dictionary word they try in their attack.

To make it more difficult, you can use random salts, one for each password. It obviously needs to be stored in the database somewhere matched up with the user account, but it does make Brute Force Attack much more difficult. Finally, you can create a salt from multiple parts, you can use the current date-time, the username, a secret phrase, a random value or a combination of all of these.

If attacker use Rainbow Attack Table, he won't find that Hash, because it wasn't created from commonly used password.

You can read more on [wiki](https://en.wikipedia.org/wiki/Salt_(cryptography)).

## Symmetric/Asymmetric Encryption
### Symmetric Encryption
### Asymmetric Encryption
## Digital Signatures



# References / Further Reading
* [Security Engineering: A Guide to Building Dependable Distributed Systems by Ross J. Anderson](https://www.cl.cam.ac.uk/~rja14/book.html)
* [Cryptography: Crash Course Computer Science #33](https://www.youtube.com/watch?v=jhXCTbFnK8o&list=PL8dPuuaLjXtNlUrzyH5r6jN9ulIgZBpdo)
* [SSCP®: Cryptography by Jason Helmick](https://app.pluralsight.com/library/courses/sscp2015-cryptography/table-of-contents)
* [The Enigma Code](https://www.youtube.com/watch?v=ncL2Fl6prH8)
