# Looking to install piWallet? Start Here!

First things first, we do not recommend hiring anyone to install piWallet for you aside from the official developer, Johnathan Martin (jmartin@fitbobcat.com)

Let's get Started -

1) Obtain Root Access to a Linux Server. Ubuntu 14.04 Works the Best

2) Install/Compile your chosen coin daemon, create the coin configuration file, note the rpcusername, rpcport and rpcpassword for later use. If the coin is a POS coin, please add 
``` 
    accounts=1
    staking=0
```
to the coin config file. 