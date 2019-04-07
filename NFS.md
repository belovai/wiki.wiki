## Install
```bash
sudo apt install nfs-kernel-server
```
## Configuration
```bash
sudo vim /etc/exports
```
Add line something like this:
```
/path/to/shared/dir 192.168.0.0/24(insecure,rw,all_squash,anonuid=1000,anongid=1000,no_subtree_check)
```
Where
* `/path/to/shared/dir` is the directory that intended to share
* `192.168.0.0/24` is the IP range to accept connections from
* `all_squash,anonuid=1000,anongid=1000` forces all reads and writes to be performed by the user/group with UID/GID
* `no_subtree_check` is a performance thing

_[source](https://serverfault.com/questions/716350/mount-nfs-volume-on-ubuntu-linux-server-from-macos-client/716351#716351)_

```bash
sudo service nfs-kernel-server restart
```

## List exports

```bash
showmount -e localhost
```

## Read / Write speedtest

```bash
time dd if=/dev/zero of=/mnt/nfs/testfile bs=16k count=128k
```

```bash
time dd if=/mnt/nfs/testfile of=/dev/null bs=16k
```

### Links:
* [https://vitux.com/install-nfs-server-and-client-on-ubuntu/](https://vitux.com/install-nfs-server-and-client-on-ubuntu/)