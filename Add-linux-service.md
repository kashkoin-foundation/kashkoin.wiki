# Create linux service to start kashkoind

***
On this page you will find description how to run kashkoind with JSON PRC as linux service. I use Ubuntu server 16.03 x64, but this description you can be applied to any of the linux versions with small changes.
1. Download latest linux version of kashkoin:

```wget https://github.com/kashkoin-foundation/kashkoin/releases/download/v1.4.5/kashkoin.v1.4.5.linux.x64bit.zip```

2. Unpack it to directory /opt/kashkoin/:

```
sudo mkdir /opt/kashkoin/
sudo unzip kashkoin.v1.4.5.linux.x64bit.zip -d /opt/kashkoin/
```

3. To start service we will use user kashkoin, so lets create it and manage permissions:

```
sudo useradd kashkoin
sudo groupadd kashkoin
sudo usermod -a -G kashkoin kashkoin
sudo chgrp -R kashkoin /opt/kashkoin/
sudo chmod -R 770 /opt/kashkoin/
```

4. Create log file and add permision to write it:

```
sudo touch /var/log/kashkoind
sudo chgrp -R kashkoin /var/log/kashkoind
sudo chmod -R 770 /var/log/kashkoind
```

5. Lets check if everything is ok. Try to run daemon with kashkoin user permission:

```
sudo -u kashkoin /opt/kashkoin/kashkoind --data-dir=/opt/kashkoin/.kashkoin --log-file=/var/log/kashkoind --restricted-rpc --enable-cors=*  --enable-blockchain-indexes --rpc-bind-ip=0.0.0.0 --rpc-bind-port=30965 --fee-address=jkhkdpe4fbJGzxJ48YJJG7C5wMg8q8QzgL2gRB6ScBRASQr3SJDaRXBHjGBVRkiLHohK97Jz6U5n6C8pg7uunDKt5wRRvULHEX
```

Stop it via entering `exit` inside daemon session.

6. To start kashkoind , we need to create service file in /etc/systemd/system:

```
nano /etc/systemd/system/kashkoind.service
```

```
[Unit]
Description=kashkoind
Documentation=http://kashkoin.ml
After=syslog.target

[Service]
User=kashkoin
ExecStart=/opt/kashkoin/kashkoind --data-dir=/opt/kashkoin/.kashkoin --log-file=/var/log/kashkoind --restricted-rpc --enable-cors=*  --enable-blockchain-indexes --rpc-bind-ip=0.0.0.0 --rpc-bind-port=30965 --fee-address=jkhkdpe4fbJGzxJ48YJJG7C5wMg8q8QzgL2gRB6ScBRASQr3SJDaRXBHjGBVRkiLHohK97Jz6U5n6C8pg7uunDKt5wRRvULHEX
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
```

Do not forget to change address to your wallet!

7. Run service:

```
sudo systemctl daemon-reload
sudo systemctl enable kashkoind.service
sudo systemctl start kashkoind.service
```

9. To check service status:

```
systemctl status kashkoind.service
```

```
● kashkoind.service - kashkoind
   Loaded: loaded (/etc/systemd/system/kashkoind.service; enabled; vendor preset: enabled)
   Active: active (running) since Sun 2018-01-07 10:44:28 EET; 48min ago
     Docs: http://kashkoin.ml
 Main PID: 14788 (kashkoind)
   CGroup: /system.slice/kashkoind.service
           └─14788 /opt/kashkoin/kashkoind --data-dir=/opt/kashkoin/.kashkoin --log-file=/var/log/kashkoind --restricted-rpc --rpc-bi
lines 1-7/7 (END)
```