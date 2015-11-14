## Installing the OpenBazaar Server on Ubuntu
- Install all required dependencies via apt-get:

`sudo apt-get install python-dev libffi-dev python-setuptools`
- Install pip:

`sudo easy_install pip`

- Clone the Server repository:

`git clone https://github.com/OpenBazaar/OpenBazaar-Server`

- Manually upgrade the `requests` module:

`sudo -H pip install --upgrade requests`

- Install all required Python modules:
```
cd OpenBazaar-Server
sudo -H pip install -r requirements.txt
sudo -H pip install -r test_requirements.txt
```

- Run checks (not really required):
`make`

- Start the Server
`python openbazaard.py start --testnet`

---

## Troubleshooting

>AttributeError: 'module' object has no attribute 'PROTOCOL_SSLv3'

Upgrade the `requests` module (again).

Please message me (@z3ntu) on WEI16416@spengergasse.at if you have more problems or edit this wiki page if anything changed.