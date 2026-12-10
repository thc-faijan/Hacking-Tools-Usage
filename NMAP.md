# Nmap Most Useful Commands for CTFs and Pentesting

| flag | Usage |
|-------|-------|
| -sC    | Default Scripts Scan |
| -sV   | getting service and version info |
| -O    | Operating System Detection |
| -vv   | Double verbose, Shows detail info |
| -oN   | Getting Text based Results | 


```bash
namp -sC -sV -vv -O  -oN result.txt 10.10.10.3 
```