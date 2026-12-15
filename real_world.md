Day 5: REAL WORLD APPLICATION.

What this lab demonstrates: This lab connects real breaches to practice: rockyou.txt shows how predictable real passwords are, Kali's yescrypt shows correct password storage, and decoding a JWT and a Base64 'hidden' API key shows why encoding is not protection, Kali uses yescrypt: slow, memory-hard and salted. That's the opposite of RockYou (plaintext), LinkedIn (fast, unsalted SHA-1) and Adobe (encryption instead of hashing). It matches the $y$ you saw in Day 2's shadow file.

Commands and output:
┌──(kali㉿kali)-[~]
└─$ ls -l /usr/share/wordlists/ 
total 136648
lrwxrwxrwx 1 root root        25 Mar 20  2026 dirb -> /usr/share/dirb/wordlists
lrwxrwxrwx 1 root root        30 Mar 20  2026 dirbuster -> /usr/share/dirbuster/wordlists
lrwxrwxrwx 1 root root        35 Mar 20  2026 dnsmap.txt -> /usr/share/dnsmap/wordlist_TLAs.txt
lrwxrwxrwx 1 root root        41 Mar 20  2026 fasttrack.txt -> /usr/share/set/src/fasttrack/wordlist.txt
lrwxrwxrwx 1 root root        45 Mar 20  2026 fern-wifi -> /usr/share/fern-wifi-cracker/extras/wordlists
lrwxrwxrwx 1 root root        28 Mar 20  2026 john.lst -> /usr/share/john/password.lst
lrwxrwxrwx 1 root root        27 Mar 20  2026 legion -> /usr/share/legion/wordlists
lrwxrwxrwx 1 root root        46 Mar 20  2026 metasploit -> /usr/share/metasploit-framework/data/wordlists
lrwxrwxrwx 1 root root        41 Mar 20  2026 nmap.lst -> /usr/share/nmap/nselib/data/passwords.lst
-rw-r--r-- 1 root root 139921507 Feb  3  2026 rockyou.txt
lrwxrwxrwx 1 root root        39 Mar 20  2026 sqlmap.txt -> /usr/share/sqlmap/data/txt/wordlist.txt
lrwxrwxrwx 1 root root        25 Mar 20  2026 wfuzz -> /usr/share/wfuzz/wordlist
lrwxrwxrwx 1 root root        37 Mar 20  2026 wifite.txt -> /usr/share/dict/wordlist-probable.txt
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ ls -lh /usr/share/wordlists/
total 134M
lrwxrwxrwx 1 root root   25 Mar 20  2026 dirb -> /usr/share/dirb/wordlists
lrwxrwxrwx 1 root root   30 Mar 20  2026 dirbuster -> /usr/share/dirbuster/wordlists
lrwxrwxrwx 1 root root   35 Mar 20  2026 dnsmap.txt -> /usr/share/dnsmap/wordlist_TLAs.txt
lrwxrwxrwx 1 root root   41 Mar 20  2026 fasttrack.txt -> /usr/share/set/src/fasttrack/wordlist.txt
lrwxrwxrwx 1 root root   45 Mar 20  2026 fern-wifi -> /usr/share/fern-wifi-cracker/extras/wordlists
lrwxrwxrwx 1 root root   28 Mar 20  2026 john.lst -> /usr/share/john/password.lst
lrwxrwxrwx 1 root root   27 Mar 20  2026 legion -> /usr/share/legion/wordlists
lrwxrwxrwx 1 root root   46 Mar 20  2026 metasploit -> /usr/share/metasploit-framework/data/wordlists
lrwxrwxrwx 1 root root   41 Mar 20  2026 nmap.lst -> /usr/share/nmap/nselib/data/passwords.lst
-rw-r--r-- 1 root root 134M Feb  3  2026 rockyou.txt
lrwxrwxrwx 1 root root   39 Mar 20  2026 sqlmap.txt -> /usr/share/sqlmap/data/txt/wordlist.txt
lrwxrwxrwx 1 root root   25 Mar 20  2026 wfuzz -> /usr/share/wfuzz/wordlist
lrwxrwxrwx 1 root root   37 Mar 20  2026 wifite.txt -> /usr/share/dict/wordlist-probable.txt
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ sudo gunzip /usr/share/wordlists/rockyou.txt.gz
[sudo] password for kali: 
gzip: /usr/share/wordlists/rockyou.txt.gz: No such file or directory
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ sudo gunzip /usr/share/wordlists/rockyou.txt   
gzip: /usr/share/wordlists/rockyou.txt: unknown suffix -- ignored
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ wc -l /usr/share/wordlists/rockyou.txt
head -20 /usr/share/wordlists/rockyou.txt
14344392 /usr/share/wordlists/rockyou.txt
123456
12345
123456789
password
iloveyou
princess
1234567
rockyou
12345678
abc123
nicole
daniel
babygirl
monkey
lovely
jessica
654321
michael
ashley
qwerty
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ grep ENCRYPT_METHOD /etc/login.defs
ENCRYPT_METHOD YESCRYPT
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ python3 - <<'EOF'
import base64, json
header  = {"alg": "HS256", "typ": "JWT"}
payload = {"user": "ade", "role": "student", "salary": 500000}
enc = lambda d: base64.urlsafe_b64encode(json.dumps(d).encode()).rstrip(b"=").decode()
print(enc(header) + "." + enc(payload) + ".<signature>")
EOF
eyJhbGciOiAiSFMyNTYiLCAidHlwIjogIkpXVCJ9.eyJ1c2VyIjogImFkZSIsICJyb2xlIjogInN0dWRlbnQiLCAic2FsYXJ5IjogNTAwMDAwfQ.<signature>
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ echo "eyJ1c2VyIjogImFkZSIsICJyb2xlIjogInN0dWRlbnQiLCAic2FsYXJ5IjogNTAwMDAwfQ==" | base64 -d; echo
{"user": "ade", "role": "student", "salary": 500000}
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ python3 -c "import random; print(random.randint(100000,999999))"
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
878811
xLoqEUuzmtbiLrUWJNlVkmIQDf-D2lgpQULojH5xbn8
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ echo "c2stbGl2ZS0xMjM0NTY3ODk=" | base64 -d; echo
sk-live-123456789
                                                                                                                                                                                                                                           
┌──(kali㉿kali)-[~]
└─$ timeout 10 openssl s_client -connect google.com:443 -tls1_3 </dev/null 2>/dev/null | grep -E "Protocol|Cipher"
timeout 10 openssl s_client -connect google.com:443 -tls1_2 </dev/null 2>/dev/null | grep -E "Protocol|Cipher"

What I learned: 
1. A real breach is sitting on your disk (rockyou.txt), and it shows how people really choose passwords.
2. Your own Kali stores passwords correctly, unlike the companies that were breached.
3. A JWT is readable by anyone, so secrets must never go inside one.
4. Weak vs secure randomness, the fix for Snippet C.
5. "Hiding" a secret with Base64 hides nothing, the Snippet F mistake.
6. Modern TLS settings on a real site.
7. -h flag with ls means Human-readable sizes (134M instead of 139921497).
8. gunzip decompresses .gz files.