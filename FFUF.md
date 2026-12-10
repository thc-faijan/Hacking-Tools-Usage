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

<span style="color: #ff5733;">Orange text</span>