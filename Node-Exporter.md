```bash
useradd --no-create-home --shell /bin/false node_exporter
wget https://github.com/prometheus/node_exporter/releases/download/v1.2.2/node_exporter-1.2.2.linux-amd64.tar.gz
tar xvfz node_exporter-1.2.2.linux-amd64.tar.gz
cp node_exporter-1.2.2.linux-amd64/node_exporter /usr/local/bin
rm -rf node_exporter-1.2.2.linux-amd64
vim /etc/systemd/system/node_exporter.service
```

```plain
[Unit]
Description=Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl start node_exporter
systemctl enable node_exporter
```