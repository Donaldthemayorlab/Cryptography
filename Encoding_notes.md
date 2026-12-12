Day 1: Encoding

What this lab demonstrates:
This lab demonstrates how to encode words; We are going to be encoding the word Powersense2026 with Base64, hex and URL
Commands and output:

┌──(kali㉿kali)-[~]
└─$ echo "Powersense2026" -n | base64                     
UG93ZXJzZW5zZTIwMjYgLW4K

┌──(kali㉿kali)-[~]
└─$ echo "UG93ZXJzZW5zZTIwMjYgLW4K" | base64 -d
Powersense2026 -n

┌──(kali㉿kali)-[~]
└─$ echo -n "PowerSense2026" | xxd -p
506f77657253656e736532303236
                                                                                                                                                                                                                                            
┌──(kali㉿kali)-[~]
└─$ echo -n "PowerSense2026" | xxd -p | xxd -r -p; echo
PowerSense2026
                                                                                                                                                                                                                                            
┌──(kali㉿kali)-[~]
└─$ python3 -c "import urllib.parse; print(urllib.parse.quote('hello world & more!'))"
hello%20world%20%26%20more%21
                                             
┌──(kali㉿kali)-[~]
└─$ python3 -c "import urllib.parse; print(urllib.parse.unquote('hello%20world%20%26%20more%21'))"
hello world & more!

What I learned: 
1. we use -n after echo to remove the newline character echo adds to avoid encoding with the newline character and then it won't be the same thing without the newline character.
2. -r means reverse. 
