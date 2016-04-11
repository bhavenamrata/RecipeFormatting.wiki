# Building SugarCRM

SugarCRM version 6.5 has been successfully installed for Ubuntu 16.04 on z Systems with the following instructions.


_**General Notes:**_ 	 
_i) When following the steps below please use a standard permission user unless otherwise specified._

_ii) A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

_iii) Add following repos in `/etc/apt/sources.list` file and upgrade the system, if any of the mentioned package on Ubuntu is missing._  
```
deb http://ports.ubuntu.com/ubuntu-ports/ xenial main restricted universe multiverse  
deb-src http://ports.ubuntu.com/ubuntu-ports/ xenial main restricted universe multiverse  
deb http://ports.ubuntu.com/ubuntu-ports/ xenial-security main restricted universe multiverse  
deb http://ports.ubuntu.com/ubuntu-ports/ xenial-updates main restricted universe multiverse  
deb-src http://ports.ubuntu.com/ubuntu-ports/ xenial-security main restricted universe multiverse  
deb-src http://ports.ubuntu.com/ubuntu-ports/ xenial-updates main restricted universe multiverse
```

## Downloading and Installing SugarCRM
1. Install the build dependencies:
      
      (Ubuntu)
     ```
    sudo apt-get install libapache2-mod-php5 libapache2-mod-perl2 php5 php5-cli php5-common php5-curl php5-dev php5-gd php5-imap php5-ldap mysql-server mysql-client unzip wget curl
     ```
     **Note:** *1. Enter password for "root" user while installing MySQL*      
               *2. For Ubuntu 16.04, php5-imap package is missing*

2. Start the MySQL service
     ```
    sudo service mysql start 
     ```
3. Create a Database for SugarCRM
     
     ```
    sudo mysql -uroot -p<password_set_during_installation>  
    mysql> CREATE DATABASE sugarcrm_db;
    mysql> CREATE USER sugarcrm_db@localhost;
    mysql> SET PASSWORD FOR sugarcrm_db@localhost= PASSWORD(“<set_password>”);
    mysql> GRANT ALL PRIVILEGES ON sugarcrm_db.* TO sugarcrm_db@localhost IDENTIFIED BY ‘<set_password>’;
    mysql> FLUSH PRIVILEGES;
    mysql> exit
     ```

4. Download and unpack the required SugarCRM source package
     ```
    cd /<source_root>/
    wget http://downloads.sourceforge.net/project/sugarcrm/1%20-%20SugarCRM%206.5.X/SugarCommunityEdition-6.5.X/SugarCE-6.5.23.zip
    unzip SugarCE-6.5.23.zip
    mv SugarCE-Full-6.5.23 sugarcrm
     ```
5. Move the `sugarcrm` folder to `/var/www` and assign the required permissions to it
     
     ```
    sudo mv sugarcrm /var/www/
    sudo chown -R www-data:www-data /var/www/sugarcrm
    sudo chmod -R 755 /var/www/sugarcrm 
     ```
6. Edit the `/etc/php/7.0/apache2/php.ini` file to set `memory_limit` to `128M` and `upload_max_filesize` to `20M`
     
     ```
    [...]
    ;memory_limit = 16M      ; Maximum amount of memory a script may consume (16MB)
    memory_limit = 128M
    [...]
    ; Maximum allowed size for uploaded files.
    ;upload_max_filesize = 2M
    upload_max_filesize = 20M
    [...]
     ```
7. Restart Apache service
    
     ```
    sudo /etc/init.d/apache2 restart
     ```
8. Create Vhost file for SugarCRM and enable it
    
    ```
    cd /etc/apache2/sites-available
    sudo touch sugarcrm.conf
    sudo a2ensite sugarcrm.conf
     ```
9. Add the following contents to `sugarcrm.conf` file

     ```
    <VirtualHost *:8080>
       ServerAdmin admin@your-domain.com
       DocumentRoot /var/www/sugarcrm/
       ServerName your-domain.com
       ServerAlias www.your-domain.com
       <Directory /var/www/sugarcrm/>
          Options FollowSymLinks
          AllowOverride All
        </Directory>
       ErrorLog /var/log/apache2/your-domain.com-error_log
       CustomLog /var/log/apache2/your-domain.com-access_log common
    </VirtualHost>
     ```

10. Edit the `/etc/apache2/apache2.conf` file to listen to 8080
    ```
    Listen 8080
     ```

10. Restart Apache service
    
     ```
    sudo /etc/init.d/apache2 restart
     ```
11. Configure SugarCRM via GUI mode

  1. Start the webbased SugarCRM installer by opening the URL `http://<server_name>/install.php`  in your browser.
  2. Proceed through the SugarCRM setup wizard by clicking next and accepting GPL licence.
  3. Then choose the type of installation (Typical/Custom).
  4. Select MySQL database type.
  5. Configure the database by entering the host name and MySQL database credentials.
  6. Continue with the site configuration by identifying administrator user with username and password.
  7. Click Install to start the installation process.
  8. Click Next when the setup is complete to navigate to the registration page(registration is optional).
  9. Enter the necessary information and click Send Registration to register the SugarCRM instance with SugarCRM; or click No Thanks to skip registration
  10. This will display the SugarCRM login page. You can now log into SugarCRM with the SugarCRM admin name and password that you specified during installation.
 

## [](#references)References:

*   [SugarCRM GUI installation steps](https://suitecrm.com/wiki/index.php/Installation)
*   [Installing SugarCRM on Ubuntu](http://www.pcquest.com/how-to-install-sugarcrm-in-ubuntu-2/)
*   [Installing SugarCRM on centos-debian-ubuntu](http://www.tecmint.com/install-sugarcrm-community-edition-on-centos-debian-ubuntu/)
