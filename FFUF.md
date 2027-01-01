# ffuf usage

| Flag 					| Usage 										|
| :--- 					| :---  										|
| -h   					| Open help pages								|
| -w   					| Specify wordlist path 						|
| -u   					| Specify URL 									|
| -recursion 			| getting sub directory within sub directory 	|
| -recursion-depth [ ]	| Recursion depth 								|
| -e 					| include extension 							|
| -fs [ ] 				| filter file size 								|
| -x 					|												|
| -d 					|												|
|   					|												|


```bash
ffuf -h
```

### Extension Fuzzing
```bash
ffuf -w /usr/share/wordlists/seclists/Discovery/Web-Content/raft-medium-extensions.txt:FUZZ -u 'http://10.49.157.94/index.phpFUZZ' -recursion -recursion-depth 2 -e .php -ic
```

### Sub-Domain Fuzzing for Bug-Huntint and External Pentesting
```bash
ffuf -w /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u https://FUZZ.myshopify.com/ 
```

### Vhost Fuzzing for CTFs  
```bash
ffuf -w /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u http://example.local/ -H 'Host: FUZZ.example.local' 
```
### after getting vhost connect to /etc/hosts otherwise u'll not get

### GET Parameter FUZZING in search key parameter
```bash
ffuf -w /usr/share/wordlists/seclists/Discovery/Web-Content/burp-parameter-names.txt:FUZZ -u http:/example.local/search.php?FUZZ=key -fs xxx
```

### Number Fuzzing
```bash
ffuf -w numbers.txt:FUZZ -u http://example.local/search.php?secret=FUZZ
```

### Post Request Fuxxing
```bash
ffuf -w /usr/share/wordlists/seclists/Discovery/Web-Content/burp-parameter-names.txt:FUZZ -u http:/example.local/login.php -X POST -d 'FUZZ=key' -H 'Content-Type: application'/x-www-form-urlencoded' -fs xxx 
```


```bash
ffuf -u http://${Target_IP}/FUZZ -w /usr/share/wordlists/seclists/Discovery/Web-Content/big.txt
```

```bash
ffuf -u http://${Target_IP}/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-files-lowercase.txt
```

```bash
ffuf -u http://${Target_IP}/indexFUZZ -w /usr/share/seclists/Discovery/Web-Content/web-extensions.txt
```

```bash
ffuf -u http://${Target_IP}/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-words-lowercase.txt -e .php,.txt
```

```bash
ffuf -u http://${Target_IP}/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories-lowercase.txt
```

```bash
ffuf -u http://${Target_IP}/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-files-lowercase.txt -fc 403
```

```bash
ffuf -u http://${Target_IP}/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-files-lowercase.txt -mc 200
```

```bash
ffuf -u http://${Target_IP}/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-files-lowercase.txt -fr '/\..*'
```


```bash
ffuf -u 'http://${Target_IP}/sqli-labs/Less-1/?FUZZ=1' -c -w /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt -fw 39
```

```bash
ffuf -u 'http://${Target_IP}/sqli-labs/Less-1/?FUZZ=1' -c -w /usr/share/seclists/Discovery/Web-Content/raft-medium-words-lowercase.txt -fw 39
```

```bash
for i in {0..255}; do echo $i; done | ffuf -u 'http://${Target_IP}/sqli-labs/Less-1/?id=FUZZ' -c -w - -fw 33
```

```bash
seq 0 255 | ffuf -u 'http://${Target_IP}/sqli-labs/Less-1/?id=FUZZ' -c -w - -fw 33
```

```bash
ffuf -u http://${Target_IP}/sqli-labs/Less-11/ -c -w /usr/share/seclists/Passwords/Leaked-Databases/hak5.txt -X POST -d 'uname=Dummy&passwd=FUZZ&submit=Submit' -fs 1435 -H 'Content-Type: application/x-www-form-urlencoded'
```

```bash
ffuf -u http://FUZZ.${Target_IP} -c -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
```

```bash
ffuf -u http://FUZZ.${Target_IP} -c -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -fs 0
```

```bash
ffuf -u http://${Target_IP} -c -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -H 'Host: FUZZ.${Target_IP}' -fs 0
```

```bash
ffuf -u http://${Target_IP}/FUZZ -c -w /usr/share/seclists/Discovery/Web-Content/common.txt -x http://127.0.0.1:8080
```

```bash
ffuf -u http://${Target_IP}/FUZZ -c -w /usr/share/seclists/Discovery/Web-Content/common.txt -replay-proxy http://127.0.0.1:8080
```

```bash
ffuf -u http://${Target_IP}/FUZZ -c -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt -ic -fs 0
```

```bash
ffuf -w /usr/share/wordlists/seclists/Discovery/Web-Content/big.txt:FUZZ -u http://try.thm/FUZZ -t 200 -e .bak -ac -ic -timeout 5 -s  -c
```

<span style="color: #ff5733;">Orange text</span>