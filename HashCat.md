**STATUS: IN THE MAKING**

# HASCAT

Hashcat is CPU and GPU password "recovery" tool. It is cross-platform, and available on Windows, macOS and Linux.
It supports a large variety of hashing algorithms, including LM Hash, NT Hash, MD4, MD5, SHA-1, SHA-2, UNIX Crypt formats and many more.

* Link to official website: [hashcatwebsite](https://hashcat.net/hashcat/)
* Link to github: [hashcat github](https://github.com/hashcat/hashcat)
## Usage
For usage please check following video on youtube:

[![Introduction to hashcat](https://img.youtube.com/vi/EfqJCKWtGiU/0.jpg)](https://www.youtube.com/watch?v=EfqJCKWtGiU)

Basic usage: `./hashcat -m <hash_type> -a <attack_mode> <hashes_file> <wordlist_file>`

Attack modes are:
* Straight
* Combination
* Brute Force
* Hybrid - Dictionary + Mask
* Hybrid - Mask + Dictionary

Important hash types for us will be:
* 0 - MD5
* 10 - MD5 ($pass.$salt)
* 20 - MD5 ($salt.$pass)
* 4110 - MD5 ($salt.md5($pass.$salt))
* 100 - SHA-1
* 1400 - SHA-256 

## Exercises