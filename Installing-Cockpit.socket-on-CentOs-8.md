### Installation
`dnf install -y cockpit`

`systemctl enable --now cockpit.socket`

`firewall-cmd --permanent --add-service=cockpit`

`firewall-cmd --reload`

### Web GUI
Go to https://address_of_machine:9090/

Login using credentials of the CentOs machine

### Installing Dashboard
`dnf install -y cockpit-dashboard && systemctl restart cockpit.socket`

### Adding Another Host
Install cockpit.socket on the machine you want to monitor

Navigate to the Dashboard on the web gui

Click the Plus icon

Follow the prompts