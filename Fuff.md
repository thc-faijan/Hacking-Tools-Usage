# ffuf usage

```bash
ffuf -h
```

### Extension Fuzzing
```bash
ffuf -w /usr/share/wordlists/seclists/Discovery/Web-Content/raft-medium-extensions.txt:FUZZ -u 'http://10.49.157.94/index.phpFUZZ' -recursion -recursion-depth 2 -e .php -ic
```

### Sub-Domain Fuzzing for Bug-Hungint and External Pentesting
```bash
ffuf -w /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u https://FUZZ.myshopify.com/ 
```

### Vhost Fuzzing for CTFs  
```bash
ffuf -w /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u http://example.local/ -H 'Host: FUZZ.example.local' 
```
### after getting vhost connect to /etc/hosts otherwise u'll not get

### GET Parameter FUZZING
```bash
ffuf 

```



| Flag | Usage 						|
| :--- | :---  						|
| -h   | Opens help 				|
| -w   | Specify wordlist path 		|
| -u   | Specify URL 				|
| -recursion | getting sub directory within sub directory |
| -recursion-depth [no]	| Recursion depth |
| -e | include extension |
| 