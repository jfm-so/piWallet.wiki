Welcome to the piWallet wiki!

# Setup Instructions

1. Setup coin daemons, mySQL & phpmyadmin on the server
2. Clone piWallet `git clone https://github.com/piWallet/piWallet`
3. Move files to your web directory `mv piWallet/ /var/www/`
4. Upload the sql file to your sql server under a new database titled "wallet" (using mysql client or phpmyadmin)
5. Edit "common.php" (Enter Coin Information, Database Information & Donation Information)
6. The wallet should now be running. Login with the default username of piWallet and the password of changeme
7. CHANGE THE PASSWORD RIGHT AWAY and enable Google 2Factor Authentication 
8. The wallet should now be running and ready to send/recieve