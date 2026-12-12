Day 2: Hashing

What this lab demonstrates: Tells us everything about hashing and different hashing algorthims

Commands and output:
──(kali㉿kali)-[~]
└─$ echo -n "PowerSense2026" | sha256sum               
3e2a44e4c5d8c817362c5f33aaf800bad9febe0d53d4c280304ea49e124ab7f3  -
                                                                                                                                                                                                                                            
┌──(kali㉿kali)-[~]
└─$ echo -n "PowerSense2027" | sha256sum
4e7af4ba2cd322418097a535422b138497f845591cff8555a561524c6704c687  -
                                                                                                                                                                                                                                            
┌──(kali㉿kali)-[~]
└─$ echo -n "PoweerSense2026" | sha256sum
3fb3bb2bd7a264fd4b6d33c1f31f12f2355c1e0ef839f44ae7f2d66ef63f84fc  -
                                                                                                                                                                                                                                            
┌──(kali㉿kali)-[~]
└─$ echo -n "PoweerSense2026" | sha256sum
3fb3bb2bd7a264fd4b6d33c1f31f12f2355c1e0ef839f44ae7f2d66ef63f84fc  -
                                                                                                                                                                                                                                            
┌──(kali㉿kali)-[~]
└─$ echo -n "PowerSense2026" | sha256sum 
3e2a44e4c5d8c817362c5f33aaf800bad9febe0d53d4c280304ea49e124ab7f3  -
                                                                                                                                                                                                                                            
┌──(kali㉿kali)-[~]
└─$ echo -n "a" | sha256sum             
ca978112ca1bbdcafac231b39a23dc4da786eff8147c4e72b9807785afee48bb  -
                                                                                                                                                                                                                                            
┌──(kali㉿kali)-[~]
└─$ sha256sum usr/bin/ls                                          
sha256sum: usr/bin/ls: No such file or directory
                                                                                                                                                                                                                                            
┌──(kali㉿kali)-[~]
└─$ ls                  
day4  day5  Desktop  Documents  Downloads  error.txt  mediroza  Music  Pictures  process.txt  Public  Templates  Videos
                                                                                                                                                                                                                                            
┌──(kali㉿kali)-[~]
└─$ cd ..
                                                                                                                                                                                                                                            
┌──(kali㉿kali)-[/home]
└─$ ls
kali
                                                                                                                                                                                                                                            
┌──(kali㉿kali)-[/home]
└─$ ls kali    
day4  day5  Desktop  Documents  Downloads  error.txt  mediroza  Music  Pictures  process.txt  Public  Templates  Videos
                                                                                                                                                                                                                                            
┌──(kali㉿kali)-[/home]
└─$ cd ..
                                                                                                                                                                                                                                            
┌──(kali㉿kali)-[/]
└─$ ls     
bin  boot  dev  etc  home  initrd.img  initrd.img.old  lib  lib32  lib64  lost+found  media  mnt  opt  proc  root  run  sbin  srv  swap  sys  tmp  usr  var  vmlinuz  vmlinuz.old
                                                                                                                                                                                                                                            
┌──(kali㉿kali)-[/]
└─$ sha256sum usr/bin/ls
833d6f9cf3ede2225d80eaa159ef78a141c92842a691179aec37d182cc808a5c  usr/bin/ls
                                                                                                                                                                                                                                            
┌──(kali㉿kali)-[/]
└─$ echo -n "test          
dquote> 
dquote>   
                                                                                                                                                                                                                                            
┌──(kali㉿kali)-[/]
└─$ echo -n "test" | md5sum
098f6bcd4621d373cade4e832627b4f6  -
                                                                                                                                                                                                                                            
┌──(kali㉿kali)-[/]
└─$ echo -n "test" | sha256sum
9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08  -
                                                                   
┌──(kali㉿kali)-[/]
└─$ echo -n "test" | sha1sum  
a94a8fe5ccb19ba61c4c0873d391e987982fbbd3  -
                                                                   
┌──(kali㉿kali)-[/]
└─$ echo -n "test" | sha512sum
ee26b0dd4af7e749aa1a8ee3c10ae9923f618980772e473f8819a5d4940e0db27ac185f8a0e1d5f84f88bc887fd67b143732c304cc5fa9ad8e6f57f50028a8ff  -
                                                                      
┌──(kali㉿kali)-[/]
└─$ echo -n "test" | sha512sum | awk '{print length($1)}'
128
                                                                       
┌──(kali㉿kali)-[/]
└─$ echo -n "test" | sha256sum | awk '{print length($1)}'
64
                                                                   
┌──(kali㉿kali)-[/]
└─$ echo -n "test" | sha1sum | awk '{print length($1)}'
40
                                                                   
┌──(kali㉿kali)-[/]
└─$ echo -n "test" | md5sum | awk '{print length($1)}'
32
                                                                   
┌──(kali㉿kali)-[/]
└─$ openssl passwd -6 -salt AAAA PowerSense2026
$6$AAAA$Irwn0Kfy1RJy7GUBqvLseKdpALuFIKwtWV.j5B6zIMEiQY45xvD5lC0fcSlsuHAqvkgSlKsKlGqZEci4JDXsk/
                                                                   
┌──(kali㉿kali)-[/]
└─$ openssl passwd -6 -salt BBBB PowerSense2026
$6$BBBB$zjN7yfxi8Ezy.19eyeWtCxo9LgIfNOtJbvmyAcph4w3EZaFka1CHnjDS49LgVT.Fs/BWMY34Gay2SP1ai26dK.
                                                                  
┌──(kali㉿kali)-[/]
└─$ openssl passwd -6 -salt AAAA PowerSense2026
$6$AAAA$Irwn0Kfy1RJy7GUBqvLseKdpALuFIKwtWV.j5B6zIMEiQY45xvD5lC0fcSlsuHAqvkgSlKsKlGqZEci4JDXsk/
                                                                  
┌──(kali㉿kali)-[/]
└─$ python3 -c "
import bcrypt
pw=b'PowerSense2026'
h1=bcrypt.hashpw(pw,bcrypt.gensalt(12)); h2=bcrypt.hashpw(pw,bcrypt.gensalt(12))
print(h1); print(h2); print('same?',h1==h2)
print('verify:',bcrypt.checkpw(pw,h1),bcrypt.checkpw(pw,h2)); print('wrong:',bcrypt.checkpw(b'Wrong',h1))
"
b'$2b$12$8icXs9KY3cWMg8rEAtFzveBEiYvRu4fz1fHnKsC7L7yNuUC.ngNeu'
b'$2b$12$UtnowLynfEyB1fvIqTe5FeFrYRVFfiZdaouge6DqUV.mSDguW0WKK'
same? False
verify: True True
wrong: False
                                                                  
┌──(kali㉿kali)-[/]
└─$ python3 -c "
import bcrypt,time
for c in (10,12,14):
    t=time.time(); bcrypt.hashpw(b'x',bcrypt.gensalt(c)); print(c,round(time.time()-t,3),'s')
"
10 0.144 s
12 0.423 s
14 1.891 s
                                                   
┌──(kali㉿kali)-[/]
└─$ hashid -m "5f4dcc3b5aa765d61d8327deb882cf99"
Analyzing '5f4dcc3b5aa765d61d8327deb882cf99'
[+] MD2 
[+] MD5 [Hashcat Mode: 0]
[+] MD4 [Hashcat Mode: 900]
[+] Double MD5 [Hashcat Mode: 2600]
[+] LM [Hashcat Mode: 3000]
[+] RIPEMD-128 
[+] Haval-128 
[+] Tiger-128 
[+] Skein-256(128) 
[+] Skein-512(128) 
[+] Lotus Notes/Domino 5 [Hashcat Mode: 8600]
[+] Skype [Hashcat Mode: 23]
[+] Snefru-128 
[+] NTLM [Hashcat Mode: 1000]
[+] Domain Cached Credentials [Hashcat Mode: 1100]
[+] Domain Cached Credentials 2 [Hashcat Mode: 2100]
[+] DNSSEC(NSEC3) [Hashcat Mode: 8300]
[+] RAdmin v2.x [Hashcat Mode: 9900]
                                                                    
┌──(kali㉿kali)-[/]
└─$ echo -n "password" | md5sum
5f4dcc3b5aa765d61d8327deb882cf99  -
What I learned: 
1. Different algorithms have different lenght.
2. hashid is used to prove a hash like give us more information about a hash.
