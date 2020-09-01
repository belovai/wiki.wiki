## Some useful linux commands I always forget.

### apt
**Hash sum mismatch**

Sometimes `apt-get update` fails with _Hash sum mismatch_ error. 
```bash
apt-get clean
rm -r /var/lib/apt/lists/*
```
Then `apt-get update` should be fine again.


### Services
**All services' status**
```bash
service --status-all
```

### Networking
**Which process using which port**
```bash
netstat -tulpn
```

### Common
**Linux version, distribution**
```bash
cat /etc/*-release
```
or
```bash
lsb_release -a
```

**Add user to a group**
```bash
adduser [user] [group]
```

**List all groups**
```bash
cut -d: -f1 /etc/group | sort
```

**Generate ssh key**
```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

**Recursive copy and keep permissions**
```bash
cp -rp from to
```