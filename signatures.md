Day 4: Signatures

What this lab demonstrates: This lab shows how HMAC and digital signatures prove integrity and authenticity, how Diffie-Hellman creates a shared secret without sending it, and how a real TLS connection uses certificates, key exchange and AES-GCM together.

Commands and output:
┌──(kali㉿kali)-[~]
└─$ rm big.txt                                                             
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ seq 1 100000 > big.txt    
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ sha256sum big.txt     
b2bc7d3f8b652d2ec96865b68ad8f80e22cca174abe1aed7889e242a747d590f  big.txt
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ sed -i '$ s/0$/1/' big.txt
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ tail -1 big.txt
100001
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ sha256sum big.txt         
90a54e210375837a10ead18b42a9eb26a88150980b092f2bdbc2a64a9ab03413  big.txt
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ echo -n "amount=5000&to=Ade" | openssl dgst -sha256 -hmac "SharedSecret"
echo -n "amount=5000&to=Ade" | openssl dgst -sha256 -hmac "SharedSecret"
echo -n "amount=9000&to=Ade" | openssl dgst -sha256 -hmac "SharedSecret"
echo -n "amount=5000&to=Ade" | openssl dgst -sha256 -hmac "WrongSecret"
SHA2-256(stdin)= b9c3492f481803f54f4c51169181d558f2851c84cf71c5248d09c71e78c91485
SHA2-256(stdin)= b9c3492f481803f54f4c51169181d558f2851c84cf71c5248d09c71e78c91485
SHA2-256(stdin)= ae0282e58d64e75c6f31de720d31d45631a73727e64d0926f5c9b12695889ac9
SHA2-256(stdin)= 9aa7e703139a1bc8cccb012878103fff077e06102964d6c20b0f64616cf2c7f3
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out priv.pem
openssl pkey -in priv.pem -pubout -out pub.pem
echo "I agree to pay N50,000 on 1 December." > contract.txt
..........+......+....+..+...+....+..+...+.......+...........+++++++++++++++++++++++++++++++++++++++*...+.......+..+...+++++++++++++++++++++++++++++++++++++++*......+.+........+....+..+..........+........+...+..........+..+.+...........+....+.....+.+........+.+............+.........+......+........+.......+...+.........+.....+...+....+........+.+..............+.............+..+...+.......+...+.........+...+...+........+....+..+....+..+.......+.....+.+............+........+.+...+...+..............+...+..........+...+............+......+..+...+......+......+....+........+...+.......+......+..+...+......+.+.........+.....+.........+.+.....+.+..+................+.....+....+......+..............+.+............+..+.+..+....+.....+...+.......+.....+.........+......+......+.......+........+..........+...+.........+......+..+...............+.......+...+..+............+.........+.......+..+...+.......+......+.....+......+...............+...+.+......+......++++++
.+.......+........+......+.........+....+..+.+.....+++++++++++++++++++++++++++++++++++++++*..................+++++++++++++++++++++++++++++++++++++++*....+...+.+.....+....+..+............+.+.........+..+...+.............+..+......+.......+..+.......+......+........+.........+..........+..+.+..............+.++++++
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ openssl dgst -sha256 -sign priv.pem -out contract.sig contract.txt
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ openssl dgst -sha256 -verify pub.pem -signature contract.sig contract.txt
Verified OK
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ sed -i 's/50,000/90,000/' contract.txt
cat contract.txt
openssl dgst -sha256 -verify pub.pem -signature contract.sig contract.txt
I agree to pay N90,000 on 1 December.
Verification failure
40D7B16EA87F0000:error:02000068:rsa routines:ossl_rsa_verify:bad signature:../crypto/rsa/rsa_sign.c:441:
40D7B16EA87F0000:error:1C880004:Provider routines:rsa_verify_directly:RSA lib:../providers/implementations/signature/rsa_sig.c:1035:
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ python3 -c "p,g,a,b=23,5,4,3;A,B=pow(g,a,p),pow(g,b,p);print('sent',A,B,'| secrets',pow(B,a,p),pow(A,b,p))"
sent 4 10 | secrets 18 18
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ python3 -c "
from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey
a=X25519PrivateKey.generate(); b=X25519PrivateKey.generate()
s1=a.exchange(b.public_key()); s2=b.exchange(a.public_key())
print('Same secret?', s1==s2); print(s1.hex())"
Same secret? True
cf1d29fa5592d31df392bc287f3139b486fcd776f862e4f570e76685f94eed5c
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ timeout 10 openssl s_client -connect google.com:443 -servername google.com </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
Could not find certificate from <stdin>
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ timeout 10 openssl s_client -connect google.com:443 -servername google.com </dev/null 2>/dev/null | grep -E "Protocol|Cipher"
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ 


What I learned: 
1. Hashes use every bit of the input. Changing the last character of a huge file changes the whole hash.
2. HMAC can't be forged without the shared secret key.
3. Digital signatures detect any change, and only the private key can create them.
4. Diffie-Hellman lets two sides build the same secret without ever sending it.
5. A real website certificate proves who the server is, and modern TLS uses everything from this week.
6. sed command is used to change a part of a file, learn more about it later.