Day 2: Encryption

What this lab demonstrates:
This lab shows how AES encrypts with a key, why ECB mode is insecure, why IVs must be unique, how GCM detects tampering, and how RSA uses a public/private key pair but is limited to small data, which is why HTTPS combines asymmetric and symmetric encryption
Commands and output:
┌──(kali㉿kali)-[~]
└─$ echo "Meet at the server room at 9PM" > secret.txt
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ openssl enc -aes-256-cbc -pbkdf2 -salt -in secret.txt -out secret.enc 
enter AES-256-CBC encryption password:
Verifying - enter AES-256-CBC encryption password:
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ xxd secret.enc
00000000: 5361 6c74 6564 5f5f b172 44ac aff0 69e7  Salted__.rD...i.
00000010: 527f 5bcf 4df8 476a 1e51 48af 4524 79b6  R.[.M.Gj.QH.E$y.
00000020: c2ed 0b46 b27b 8168 b5b1 fbf1 0afe e154  ...F.{.h.......T
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ openssl enc -d -aes-256-cbc -pbkdf2 -in secret.enc
enter AES-256-CBC decryption password:
Meet at the server room at 9PM
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ openssl enc -d -aes-256-cbc -pbkdf2 -in secret.enc
enter AES-256-CBC decryption password:
bad decrypt
408726FBEB7F0000:error:1C800064:Provider routines:ossl_cipher_unpadblock:bad decrypt:../providers/implementations/ciphers/ciphercommon_block.c:107:
e   r;o? :_                                                                                                                                                                                                                                              
┌──(kali㉿kali)-[~]
└─$ KEY=00112233445566778899aabbccddeeff
IV=000102030405060708090a0b0c0d0e0f
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ printf 'YELLOW SUBMARINE%.0s' 1 2 3 4 | openssl enc -aes-128-ecb -K $KEY -nopad | xxd
00000000: b51d 4d3f 893b a184 c904 b92c 18dc add3  ..M?.;.....,....
00000010: b51d 4d3f 893b a184 c904 b92c 18dc add3  ..M?.;.....,....
00000020: b51d 4d3f 893b a184 c904 b92c 18dc add3  ..M?.;.....,....
00000030: b51d 4d3f 893b a184 c904 b92c 18dc add3  ..M?.;.....,....
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ printf 'YELLOW SUBMARINE%.0s' 1 2 3 4 | openssl enc -aes-128-cbc -K $KEY -iv $IV -nopad | xxd
00000000: c2ce fc3c 21af 04bb 9569 420d 9c3c 1f30  ...<!....iB..<.0
00000010: 2d57 3d9e 2cd9 50a8 14aa f5f8 638e 512b  -W=.,.P.....c.Q+
00000020: 3af8 e9db afa9 86c3 e04c f7d2 3c88 ae46  :........L..<..F
00000030: eab7 99d7 1780 328c 7bfb 9a26 88f2 264a  ......2.{..&..&J
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ echo -n "same message" | openssl enc -aes-128-cbc -K $KEY -iv $IV | xxd
echo -n "same message" | openssl enc -aes-128-cbc -K $KEY -iv $IV | xxd
echo -n "same message" | openssl enc -aes-128-cbc -K $KEY -iv ffffffffffffffffffffffffffffffff | xxd
00000000: a03e 90d9 eefc 37ce 3036 5540 8087 f2e6  .>....7.06U@....
00000000: a03e 90d9 eefc 37ce 3036 5540 8087 f2e6  .>....7.06U@....
00000000: 3076 4488 591d 3d37 80da 7b96 1d77 3b8b  0vD.Y.=7..{..w;.
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ python3 - <<'EOF'
import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.exceptions import InvalidTag

key = AESGCM.generate_key(bit_length=256)
aes = AESGCM(key)
nonce = os.urandom(12)

ct = aes.encrypt(nonce, b"Transfer N5000 to Ade", None)
print("ciphertext+tag:", ct.hex())
print("decrypted:", aes.decrypt(nonce, ct, None))

tampered = bytearray(ct); tampered[0] ^= 1
try:
    aes.decrypt(nonce, bytes(tampered), None)
except InvalidTag:
    print("Tampering detected — decryption refused")
EOF
ciphertext+tag: 41ed92599910a2b945eeddb48bf1a09056c4f5981c5615ea2bd622185af9548e81802b55cb
decrypted: b'Transfer N5000 to Ade'
Tampering detected — decryption refused
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out rsa_private.pem
..+...+.+......+..+.+......+.....+......+...+.........+.......+....................+.+.....+............+.+++++++++++++++++++++++++++++++++++++++*.............+..+.............+...+.....+.........+...+..........+.....................+..............+...+...+....+..+.........+....+...........+....+..+.+..+.+......+...........+....+......+..+......+....+..+...+.......+......+..+......+.+......+....................+...+......+...+.......+.....+................+..+...+.......+...+...+++++++++++++++++++++++++++++++++++++++*....+..+.........+....+......+......+...........++++++
.+........+.......+..+...+.+.........+.....+++++++++++++++++++++++++++++++++++++++*.+.......+.....+....+.........+.....+...+++++++++++++++++++++++++++++++++++++++*....+...+.+...+........+....+......+........+............+...+.......+................................+.......+...+.....+.+.....+.......+..+.+..+.......++++++
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ openssl pkey -in rsa_private.pem -pubout -out rsa_public.pem
cat rsa_public.pem
-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAvKqGUlbkjuj04mYO+RBS
ga8xvShDvL5tAi1+lWCRvwe713qHkT72uc4yznQdJibl6pv/h0j18ixGxfAPr8xd
DTAhN0lE5UC9ZXHminPgWyA3gUJknb7RHzFMmBKyg0eDm7oE9WAWZTIvAzdiyFGA
SoNrC5vMoP6INBd0qw7/GiTL1osQXDcnGZDE5HYsCIAratWcJtSKJHgEIwthxpeD
QmaV6VnPwjQBt4dx5fys6y6mX0IueliDePX0d78nWsTzgwqHuli7PBuUTkh6b2qP
8sTz29ETuMzXtp5OiWTbws8aWIi3MyEWAxJ3Ejy9M78RuvVpwletTxdLwazRsOTt
/wIDAQAB
-----END PUBLIC KEY-----
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ echo "only the private key can read this" > msg.txt
openssl pkeyutl -encrypt -pubin -inkey rsa_public.pem -pkeyopt rsa_padding_mode:oaep -in msg.txt -out msg.enc
openssl pkeyutl -decrypt -inkey rsa_private.pem -pkeyopt rsa_padding_mode:oaep -in msg.enc
only the private key can read this
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ head -c 300 /dev/urandom > big.bin
openssl pkeyutl -encrypt -pubin -inkey rsa_public.pem -pkeyopt rsa_padding_mode:oaep -in big.bin -out big.enc
Public Key operation error
4077E203887F0000:error:0200006E:rsa routines:ossl_rsa_padding_add_PKCS1_OAEP_mgf1_ex:data too large for key size:../crypto/rsa/rsa_oaep.c:99:
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out ec_private.pem
ls -l rsa_private.pem ec_private.pem
-rw------- 1 kali kali  241 Dec 13 08:44 ec_private.pem
-rw------- 1 kali kali 1704 Dec 13 08:41 rsa_private.pem

What I learned: 
1. Encryption needs the key. The wrong password fails, unlike encoding.
2. ECB leaks patterns and CBC hides them.
3. Reusing an IV makes identical messages look identical.
4. AES-GCM detects tampering, and plain encryption doesn't.
5. RSA works with a key pair, but can only encrypt a tiny amount of data, which is why hybrid encryption exists.
6. ECC keys are much smaller than RSA keys.
7. pbkdf2 turns password into key while encrypting.