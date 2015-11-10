## Installing the OpenBazaar Server on Ubuntu
- Install all required dependencies via apt-get:
`sudo apt-get install python-dev libffi-dev python-pylint-common`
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

- Build the program:
`make`

- Start the Server
`python openbazaard.py start`

## Troubleshooting
coming soon