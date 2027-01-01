```bash
sudo echo '${Target_IP} cyberlens.thm' >> /etc/hosts
```

# Nmap

```bash
nmap -sn ${Target_IP} #Ping Scan
```

```bash
nmap -sS -p- -T4 --open ${Target_IP} #TCP SYN + All Ports Scan
```

```bash
namp -sVC -O ${Target_IP} -p${Ports}
```

```bash
nmap 
```

# Feroxbuster

```bash
feroxbuster -w 
```











# ffuf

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

# Setting up Python Virtual ENV

```bash
sudo apt-get upgrade python3
sudo apt-get install python3-venv

mkdir bhp 
cd bhp 
python3 -m venv venv3
source venv3/bin/activate
python
pip search hashcrack
pip install lxml
```