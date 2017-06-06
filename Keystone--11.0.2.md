# Building Keystone

Below versions of Keystone are available in respective distributions at the time of this recipe creation:  

  * Ubuntu 16.04 has `9.0.0`
  * Ubuntu 16.10 has `10.0.0`

The instructions provided below specify the steps to build Keystone stable/Ocata version 11.0.2 on IBM z Systems for following distributions:
*	RHEL (7.1, 7.2, 7.3)
*	SLES (12, 12 SP1, 12 SP2)
*	Ubuntu (16.04, 16.10)

_**General notes:**_ 

* When following the steps below please use a standard permission user unless otherwise specified 
* A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it

### Step 1: Install the dependencies

* RHEL (7.1, 7.2, 7.3)  

	```
	sudo yum install gcc git python-setuptools python-lxml curl python-ldap sqlite-devel openldap-devel python-devel libxslt-devel openssl-devel MySQL-python net-tools libffi-devel which openssl httpd httpd-devel memcached python-memcached mod_wsgi mariadb mariadb-server postgresql-devel
    sudo easy_install pip
	sudo pip install mod_wsgi python-memcached functools32 python-openstackclient requests==2.10.0
	```
* SLES (12, 12 SP1, 12 SP2)  

	```
	sudo zypper install gcc git-core python-setuptools python-lxml curl python-ldap openldap2-devel libffi-devel openssl-devel python-devel libxslt-devel python-mysql net-tools which openssl apache2 apache2-devel python-xml mariadb postgresql-devel   
    sudo easy_install pip    
    sudo pip install mod_wsgi python-memcached functools32 python-openstackclient requests==2.10.0
	```
* Ubuntu (16.04, 16.10)  

	```
	sudo apt-get update 
	sudo apt-get install -y build-essential libncurses-dev git wget cmake gcc make tar libpcre3-dev bison scons libboost-dev libboost-program-options-dev openssl dh-autoreconf libssl-dev python-setuptools python-lxml curl python-ldap python-dev libxslt-dev net-tools libffi-dev apache2-dev python-mysqldb apache2 libapache2-mod-wsgi mysql-server python-pkgconfig  python-psycopg2
    sudo easy_install pip    
    sudo pip install mod_wsgi python-memcached functools32 python-openstackclient requests==2.10.0
	```

### Step 2: Configure and start MariaDB server

* Initialize MariaDB server

  * RHEL (7.1, 7.2, 7.3) and SLES (12, 12 SP1, 12 SP2)   
      ```
      sudo /usr/bin/mysql_install_db --user=mysql
      ```

  * Ubuntu (16.04, 16.10)
      ```
      sudo /usr/sbin/mysqld --initialize --user=mysql --datadir=/var/lib/mysql/data
      ```

* Configure Log folder SLES (12, 12 SP1, 12 SP2) and Ubuntu (16.04, 16.10)
  ```
  sudo mkdir -p  /var/log/mysql 
  sudo mkdir /var/run/mysqld      #(For Ubuntu only)
  sudo chown -R mysql:mysql /var/run/mysqld  #(For Ubuntu only)
  ```
* Start MariaDB service  
  ```
  sudo /usr/bin/mysqld_safe --user=mysql & 
  ```
	
## Step 3: Create user and grant privileges on Keystone database

_**Note**_:   
*   ```<KEYSTONE_HOST_IP>```- IP of your machine where you are installing Keystone Service
*   ```<DB_HOST> ``` - IP or HostName of machine,where the MariaDB service is running eg 127.0.0.1
*   ```<KEYSTONE_DBPASS>``` -  database password for Keystone
*   ```<PASSWORD>``` - database password for root user

Follow below instruction to create Keystone database and grant required privileges:

* Connect to MySQL using your credentials  

	```
	mysql -u root -h <DB_HOST> -p 
	```
*  Create database, grant privileges to "keystone" user and exit  

	```
	CREATE DATABASE keystone;
	GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'%' IDENTIFIED BY '<KEYSTONE_DBPASS>';
	GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'localhost' IDENTIFIED BY '<KEYSTONE_DBPASS>';
	exit
	```  
	
## Step 4: Download source code and install Keystone
	
    cd /<source_root>/
	git clone https://github.com/openstack/keystone.git
    cd keystone/
    git checkout 11.0.2
    sudo pip install -r requirements.txt
    sudo pip install -r test-requirements.txt 
    sudo python setup.py install
	
## Step 5: Configure Keystone  

    sudo cp -r etc/ /etc/keystone
    cd /etc/keystone/
    sudo mv keystone.conf.sample keystone.conf
    sudo mv logging.conf.sample logging.conf
	export OS_KEYSTONE_CONFIG_DIR=/etc/keystone

* Edit `keystone.conf` file as shown below

  ```diff
  @@ -711,7 +711,7 @@
   # Deprecated group/name - [DATABASE]/sql_connection
   # Deprecated group/name - [sql]/connection
   #connection = <None>
  -
  +connection = mysql://keystone:<KEYSTONE_DBPASS>@<DB_HOST>/keystone
   # The SQLAlchemy connection string to use to connect to the slave database.
   # (string value)
   #slave_connection = <None>
  @@ -2829,7 +2829,7 @@
   # setup. `fernet` tokens do not need to be persisted at all, but require that
   # you run `keystone-manage fernet_setup` (also see the `keystone-manage
   # fernet_rotate` command). (string value)
  -#provider = fernet
  +provider = fernet

   # Entry point for the token persistence backend driver in the
   # `keystone.token.persistence` namespace. Keystone provides `kvs` and `sql`

  ```         

* Populate Keystone database  

	```
	keystone-manage db_sync 
	``` 
	
## Step 6: Initialize fernet key repository
_**Note:** Add a user `keystone` with home directory and group `keystone` before performing steps ahead._
  
	sudo mkdir /etc/keystone/fernet-keys
	sudo chown -R keystone:keystone fernet-keys
	sudo keystone-manage fernet_setup --keystone-user keystone --keystone-group keystone
	sudo keystone-manage credential_setup --keystone-user keystone --keystone-group keystone
	
## Step 7: Bootstrap the Identity service
	
	keystone-manage bootstrap --bootstrap-password ADMIN_PASS \
	--bootstrap-admin-url http://<KEYSTONE_HOST_IP>:35357/v3/ \
	--bootstrap-internal-url http://<KEYSTONE_HOST_IP>:5000/v3/ \
	--bootstrap-public-url http://<KEYSTONE_HOST_IP>:5000/v3/ \
	--bootstrap-region-id RegionOne

	
## Step 8: Start Keystone service

Follow below instructions to enable wsgi to serve Keystone requests

* #### Edit httpd.conf

  * RHEL (7.1, 7.2, 7.3) 

	* Add below content at end of **/etc/httpd/conf/httpd.conf** file:
	
        ```
        ServerName <KEYSTONE_HOST_IP>
        Include /etc/httpd/sites-enabled/	
        ```                

  * SLES (12, 12 SP1, 12 SP2)

	* Add below content at end of **/etc/apache2/httpd.conf** file:
	
        ```
        ServerName <KEYSTONE_HOST_IP>
        Include /etc/apache2/sites-enabled/
        LoadModule wsgi_module /usr/lib64/python2.7/site-packages/mod_wsgi/server/mod_wsgi-py27.so	
        ```        
	
    _**Note**_: Comment out the below line in **/etc/apache2/httpd.conf** file if it exist:

		Include /etc/apache2/sysconfig.d/include.conf

  * Ubuntu (16.04, 16.10)

    * Add below content at end of **/etc/apache2/apache2.conf** file:
    
        ```
        ServerName <KEYSTONE_HOST_IP>
        ```        

* #### Add wsgi-keystone.conf

  * RHEL (7.1, 7.2, 7.3) 

	```
	cd /etc/httpd/
	sudo mkdir sites-available
	sudo mkdir sites-enabled
	```

	Create file "wsgi-keystone.conf" under /etc/httpd/sites-available/ and add below contents to it:
	```
	Listen 5000
	Listen 35357

	<VirtualHost *:5000>
	  WSGIDaemonProcess keystone-public processes=5 threads=1 user=keystone group=keystone display-name=%{GROUP}
	  WSGIProcessGroup keystone-public
	  WSGIScriptAlias / /usr/bin/keystone-wsgi-public
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	  LimitRequestBody 114688
	  <IfVersion >= 2.4>
		ErrorLogFormat "%{cu}t %M"
	  </IfVersion>
	  ErrorLog /var/log/httpd/keystone.log
	  CustomLog /var/log/httpd/keystone_access.log combined

	  <Directory /usr/bin>
		  <IfVersion >= 2.4>
			  Require all granted
		  </IfVersion>
		  <IfVersion < 2.4>
			  Order allow,deny
			  Allow from all
		  </IfVersion>
	  </Directory>
	</VirtualHost>

	<VirtualHost *:35357>
	  WSGIDaemonProcess keystone-admin processes=5 threads=1 user=keystone group=keystone display-name=%{GROUP}
	  WSGIProcessGroup keystone-admin
	  WSGIScriptAlias / /usr/bin/keystone-wsgi-admin
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	  LimitRequestBody 114688
	  <IfVersion >= 2.4>
		ErrorLogFormat "%{cu}t %M"
	  </IfVersion>
	  ErrorLog /var/log/httpd/keystone.log
	  CustomLog /var/log/httpd/keystone_access.log combined

	  <Directory /usr/bin>
		  <IfVersion >= 2.4>
			  Require all granted
		  </IfVersion>
		  <IfVersion < 2.4>
			  Order allow,deny
			  Allow from all
		  </IfVersion>
	  </Directory>
	</VirtualHost>

	Alias /identity /usr/bin/keystone-wsgi-public
	<Location /identity>
	  SetHandler wsgi-script
	  Options +ExecCGI

	  WSGIProcessGroup keystone-public
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	</Location>

	Alias /identity_admin /usr/bin/keystone-wsgi-admin
	<Location /identity_admin>
	  SetHandler wsgi-script
	  Options +ExecCGI

	  WSGIProcessGroup keystone-admin
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	</Location>		
	```
  * SLES (12, 12 SP1, 12 SP2) 

	```
	cd /etc/apache2/
	sudo mkdir sites-available
	sudo mkdir sites-enabled
	```
	
	Create file "wsgi-keystone.conf" under /etc/apache2/sites-available/ and add below contents to it:
	```diff
	Listen 5000
	Listen 35357

	<VirtualHost *:5000>
	  WSGIDaemonProcess keystone-public processes=5 threads=1 user=keystone group=keystone display-name=%{GROUP}
	  WSGIProcessGroup keystone-public
	  WSGIScriptAlias / /usr/bin/keystone-wsgi-public
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	  LimitRequestBody 114688
	  LoadModule version_module /usr/lib64/apache2/mod_version.so
	  <IfVersion >= 2.4>
		ErrorLogFormat "%{cu}t %M"
	  </IfVersion>
	  ErrorLog /var/log/apache2/keystone.log
	  CustomLog /var/log/apache2/keystone_access.log combined

	  <Directory /usr/bin>
		  <IfVersion >= 2.4>
			  Require all granted
		  </IfVersion>
		  <IfVersion < 2.4>
			  Order allow,deny
			  Allow from all
		  </IfVersion>
	  </Directory>
	</VirtualHost>

	<VirtualHost *:35357>
	  WSGIDaemonProcess keystone-admin processes=5 threads=1 user=keystone group=keystone display-name=%{GROUP}
	  WSGIProcessGroup keystone-admin
	  WSGIScriptAlias / /usr/bin/keystone-wsgi-admin
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	  LimitRequestBody 114688
	  <IfVersion >= 2.4>
		ErrorLogFormat "%{cu}t %M"
	  </IfVersion>
	ErrorLog /var/log/apache2/keystone.log
	  CustomLog /var/log/apache2/keystone_access.log combined

	  <Directory /usr/bin>
		  <IfVersion >= 2.4>
			  Require all granted
		  </IfVersion>
		  <IfVersion < 2.4>
			  Order allow,deny
			  Allow from all
		  </IfVersion>
	  </Directory>
	</VirtualHost>

	Alias /identity /usr/bin/keystone-wsgi-public
	<Location /identity>
	  SetHandler wsgi-script
	  Options +ExecCGI

	  WSGIProcessGroup keystone-public
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	</Location>

	Alias /identity_admin /usr/bin/keystone-wsgi-admin
	<Location /identity_admin>
	  SetHandler wsgi-script
	  Options +ExecCGI

	  WSGIProcessGroup keystone-admin
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	</Location>
	```

  * Ubuntu (16.04, 16.10)

	```
	cd /etc/apache2/
	sudo mkdir -p sites-available
	sudo mkdir -p sites-enabled
	```
	
	Create file "wsgi-keystone.conf" under /etc/apache2/sites-available/ and add below contents to it:
	```diff

	 Listen 5000
	Listen 35357

	<VirtualHost *:5000>
	  WSGIDaemonProcess keystone-public processes=5 threads=1 user=keystone group=keystone display-name=%{GROUP}
	  WSGIProcessGroup keystone-public
	  WSGIScriptAlias / /usr/local/bin/keystone-wsgi-public
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	  LimitRequestBody 114688
	  <IfVersion >= 2.4>
		ErrorLogFormat "%{cu}t %M"
	  </IfVersion>
	  ErrorLog /var/log/apache2/keystone.log
	  CustomLog /var/log/apache2/keystone_access.log combined

	  <Directory /usr/local/bin>
		  <IfVersion >= 2.4>
			  Require all granted
		  </IfVersion>
		  <IfVersion < 2.4>
			  Order allow,deny
			  Allow from all
		  </IfVersion>
	  </Directory>
	</VirtualHost>

	<VirtualHost *:35357>
	  WSGIDaemonProcess keystone-admin processes=5 threads=1 user=keystone group=keystone display-name=%{GROUP}
	  WSGIProcessGroup keystone-admin
	  WSGIScriptAlias / /usr/local/bin/keystone-wsgi-admin
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	  LimitRequestBody 114688
	  <IfVersion >= 2.4>
		ErrorLogFormat "%{cu}t %M"
	  </IfVersion>
	  ErrorLog /var/log/apache2/keystone.log
	  CustomLog /var/log/apache2/keystone_access.log combined

	  <Directory /usr/local/bin>
		  <IfVersion >= 2.4>
			  Require all granted
		  </IfVersion>
		  <IfVersion < 2.4>
			  Order allow,deny
			  Allow from all
		  </IfVersion>
	  </Directory>
	</VirtualHost>

	Alias /identity /usr/local/bin/keystone-wsgi-public
	<Location /identity>
	  SetHandler wsgi-script
	  Options +ExecCGI

	  WSGIProcessGroup keystone-public
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	</Location>

	Alias /identity_admin /usr/local/bin/keystone-wsgi-admin
	<Location /identity_admin>
	  SetHandler wsgi-script
	  Options +ExecCGI

	  WSGIProcessGroup keystone-admin
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	</Location>

	```
	
* #### Enable the Identity service virtual host

  * RHEL (7.1, 7.2, 7.3) 

	```
	sudo ln -s /etc/httpd/sites-available/wsgi-keystone.conf /etc/httpd/sites-enabled 
	```

  * SLES (12, 12 SP1, 12 SP2) and Ubuntu (16.04, 16.10)

	```
	sudo ln -s /etc/apache2/sites-available/wsgi-keystone.conf /etc/apache2/sites-enabled
	```
	
* #### Start apache service 

  * RHEL (7.1, 7.2, 7.3) and SLES (12 SP1, 12 SP2) 

	```
	sudo /usr/sbin/httpd 
	```
  * SLES 12  

	```
	sudo /usr/sbin/httpd2 
	```	
  * Ubuntu (16.04, 16.10)

	```
	sudo service apache2 start 
	```
	
_**Note**_: 

* This command internally starts Keystone service  
* Comment ulimit section if required, in file `/usr/sbin/apache2ctl` and restart apache
  
### Step 9: Verify Keystone installation  

* Set variables
	```
	export OS_USERNAME=admin 
	export OS_PASSWORD=ADMIN_PASS 
	export OS_PROJECT_NAME=admin
	export OS_USER_DOMAIN_NAME=Default 
	export OS_PROJECT_DOMAIN_NAME=Default 
	export OS_AUTH_URL=http://<KEYSTONE_HOST_IP>:35357/v3 
	export OS_IDENTITY_API_VERSION=3 
	```
	
Run any Keystone command and check if it succeeds. For example 
	```
	openstack service list
	openstack token issue
	```
### References:
https://docs.openstack.org/project-install-guide/ocata/   
http://docs.openstack.org/developer/keystone/installing.html