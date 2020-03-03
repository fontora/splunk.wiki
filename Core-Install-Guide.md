`$ sudo mkdir /etc/systemd/system/Splunkd.service.d`

```
$ sudo cat >/etc/systemd/system/Splunkd.service.d/limits.conf <<EOF
[Service]
LimitCORE=0
LimitFSIZE=infinity
LimitNOFILE=65536
LimitNPROC=20480
EOF
```
```
$ sudo cat >/etc/systemd/system/disable-thp.service <<EOF
[Unit]
Description=Disable Transparent Huge Pages (THP)

[Service]
Type=simple
ExecStart=/bin/sh -c "echo 'never' > /sys/kernel/mm/transparent_hugepage/enabled && echo 'never' > /sys/kernel/mm/transparent_hugepage/defrag"

[Install]
WantedBy=multi-user.target
EOF
```
$ sudo systemctl daemon-reload
$ sudo systemctl start disable-thp.service
$ sudo systemctl restart Splunkd
$ sudo grep ulimit /opt/splunk/var/log/splunk/splunkd.log