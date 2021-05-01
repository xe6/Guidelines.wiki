# SSH

```bash
ssh {user}@{host}
```

#### Download from server via SCP
`scp -P 22 -r user@0.0.0.0:/home/user/Projects/my-server-project .`

Where: 
- -P is custom port (not necessary)
- user - SSH username
- 0.0.0.0 - SSH host
- . - Directory to download to



#### Move files to the server
```bash
rsync -av . root@0.0.0.0:~/website.com
```

##### RSYNC CheatSheet
[Rsync (Remote Sync): 10 Practical Examples of Rsync Command in Linux](https://www.tecmint.com/rsync-local-remote-file-synchronization-commands/)

#### SSH In-Depth work > Encrytpion types, hashing
1. Symmetrical Encryption

*Uses one secret key for both the encryption and decryption by both parties*


*With symmetric encryption anyone who possesses the a key can decrypt the message being transferred*

2. Asymmetrical Encryption

*Uses two separate keys for encryption and decryption*
(Public keys and Private keys)

###### Important
Public key encrypts the message, private key decrypts it (cyphered with respective Public key of the exact pair Public-Private)

Article to read: Diffie Hillman Key Exchange

_Extra videos_
https://www.youtube.com/watch?v=NmM9HA2MQGI

https://www.youtube.com/watch?v=Yjrfm_oRO0w

https://www.youtube.com/watch?v=vsXMMT2CqqE&t=

https://www.youtube.com/watch?v=NF1pwjL9-DE

3. Hashing

One-way hash functions

"Message" --> HASH FUNCTION () --> asdadjadjqwjeqdasdnadjnajd
"asdadjadjqwjeqdasdnadjnajd" --> HASH FUNCTION () --> Message

In SSH Hashing is used to verify validity of the initial message (ensure that it was not modified during transmission)

Each message contains Hash MAC (addition) which is obligatory to be decyphered on the end target location

-----

#### What happens when SSH connection is requested
1. Diffie-Hellman Key Exchange
2. Arrive at Symmetric Key
3. Make sure of no funny business
4. Authenticate User

#### Generate SSH Key (ID-RSA)
```bash
ssh-keygen -t rsa -b 4096 -C "admin@ezic.io"
```

_Add a public key on the server to authorized hosts:_
```bash
cd ~/.ssh
vim authorized_keys
#Copy & Paste your public key
```

_SSH Tunnelling_
```bash
ssh -tt srv1@10.1.0.11 ssh -tt srv2@10.1.0.12 ...
```
