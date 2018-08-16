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

## Salting
## Symmetric/Asymmetric Encryption
### Symmetric Encryption
### Asymmetric Encryption
## Digital Signatures



# References / Further Reading
* [Security Engineering: A Guide to Building Dependable Distributed Systems by Ross J. Anderson](https://www.cl.cam.ac.uk/~rja14/book.html)
* [Cryptography: Crash Course Computer Science #33](https://www.youtube.com/watch?v=jhXCTbFnK8o&list=PL8dPuuaLjXtNlUrzyH5r6jN9ulIgZBpdo)
* [SSCP®: Cryptography by Jason Helmick](https://app.pluralsight.com/library/courses/sscp2015-cryptography/table-of-contents)
* [The Enigma Code](https://www.youtube.com/watch?v=ncL2Fl6prH8)
