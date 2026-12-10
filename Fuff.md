# ffuf usage

```bash
ffuf -h
```

```bash
ffuf -w /usr/share/wordlists/seclists/Discovery/Web-extension.txt:FUZZ -u 'http://example.com/indexFUZZ' -ic 
```


| Flag | Usage |
| :--- | :---  |
| -h   | help |
| -w   | wordlist |
| -u   | URL |
