## Ubuntu intallation
### Prepare Ubuntu 16.04
This bot require Python 3.6 and TA-LIB
**Install Python 3.6**
```
add-apt-repository ppa:jonathonf/python-3.6
apt-get update
apt-get install python3.6 python3.6-venv
```
**Install TA-LIB**
Official webpage: https://mrjbq7.github.io/ta-lib/install.html
```
wget http://prdownloads.sourceforge.net/ta-lib/ta-lib-0.4.0-src.tar.gz
tar xvzf ta-lib-0.4.0-src.tar.gz
cd ta-lib
./configure --prefix=/usr
make
make install
cd ..
rm -rf ./ta-lib*
```
### Setup the project
```
git clone git@github.com:gcarq/freqtrade.git
cd cryptobot/
git checkout custom_setup
python3.6 -m venv .env
source .env/bin/activate
pip3.6 install -r requirements.txt
pip3.6 install -e .
pip3.6 install hyperopt
```
## Create config
```
cp config.json.example config.json
```
Do not forget to put the bot in Dry-run `"dry_run": true,` otherwise it will start to buy and sell coins.
For more detail read README.md
## Start the bot
```
python3.6 ./freqtrade/main.py -c config.json --dynamic-whitelist
```

Thanks to [glonlas](https://github.com/glonlas) for the tutorial