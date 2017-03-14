* sudo add-apt-repository ppa:yannubuntu/boot-repair 
* sudo apt-get update
* sudo apt-get install -y boot-repair && boot-repair


* sudo add-apt-repository ppa:danielrichter2007/grub-customizer
* sudo apt-get update
* sudo apt-get install grub-customizer

* sudo apt install lamp-server^
* sudo apt install phpmyadmin
* sudo ln -s /etc/phpmyadmin/apache.conf /etc/apache2/conf-available/phpmyadmin.conf
* sudo a2enconf phpmyadmin.conf
* sudo a2enmod rewrite
* sudo nano /etc/apache2/apache2.conf -> Allow All
* sudo service apache2 reload

* sudo adduser <username> www-data
* sudo chown -R www-data:www-data /var/www
* sudo chmod -R g+rwX /var/www

* sudo apt instal chromium-browser-l10n
* curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
* sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/microsoft.gpg
* sudo sh -c 'echo "deb [arch=amd64] http://packages.microsoft.com/repos/vscode stable main" > /etc/apt/sources.list.d/vscode.list'
* sudo apt-get update
* sudo apt-get install code
* sudo apt install git
* sudo add-apt-repository ppa:graphics-drivers/ppa && sudo apt update
* sudo apt install nvidia-378