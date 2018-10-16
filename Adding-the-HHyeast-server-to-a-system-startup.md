In order for the flask server to start automatically whenever the machine is restarted
- Put the commands needed to start the server in a script somewhere (`start-server.sh` in our case). Remember you'll be running this as su, so you might want to change user for certain things.
```
#!/bin/bash
cd /home/ilektra/HHyeast-server
export FLASK_APP=hello.py
export FLASK_DEBUG=0

sudo -u ilektra -E -H -- flask run --host=0.0.0.0 &>/home/ilektra/server.out &
```
- Define a service that calls this script in eg. `/etc/systemd/system/hhyeast-server.service`:
```
[Unit]
Description=Start flask app for hhyeast server

[Service]
ExecStart=/home/ilektra/HHyeast-server/start-server.sh
Type=simple
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```
- Link this service to the systemd with `systemctl enable hhyeast-server`.
- Now it should work. To check before restarting the server, try `systemctl start hhyeast-server` or `systemctl restart hhyeast-server`