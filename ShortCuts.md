# Adding IP in hosts file

```bash
sudo echo '${Target_IP} cyberlens.thm' >> /etc/hosts
```

# Ping Scan using *Nmap*

```bash
nmap -sn ${Target_IP}
```

# TCP SYN + All Ports Scan using *nmap*

```bash
nmap -sS -p- -T4 --open ${Target_IP} 
```

# Service + Version + Default Script + Operating System Scan using *nmap*

```bash
namp -sVC -O ${Target_IP} -p${Ports}
```

# Feroxbuster

```bash
feroxbuster -w 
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