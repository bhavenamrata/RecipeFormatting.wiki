# Building collectd exporter  

The instructions provided below specify the steps to build [Node exporter](https://github.com/prometheus/node_exporter) version 0.15.2 on Linux on IBM Z for the following distributions:
*	RHEL (7.3, 7.4)   
*	SLES (12 SP2, 12 SP3) 
*	Ubuntu (16.04, 17.10, 18.04)  


_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Install dependencies

#### 1.1) Install dependencies 
* RHEL (7.3, 7.4)   

        sudo yum install -y make cmake gcc wget tar git  

* SLES (12 SP2, 12 SP3)   
        
        sudo zypper install -y make cmake gcc gcc-c++ wget tar git    

* Ubuntu (16.04, 17.10, 18.04)   

        sudo apt-get install -y make cmake gcc g++ wget tar git  

#### 1.2) Other dependencies  
* Go
   
   * UBUNTU (16.04, 17.10), RHEL and SLES
      
      ```shell
         wget https://storage.googleapis.com/golang/go1.10.0.linux-s390x.tar.gz
         chmod ugo+r go1.10.0.linux-s390x.tar.gz
         sudo tar -C /usr/local -xzf go1.10.0.linux-s390x.tar.gz
         export PATH=$PATH:/usr/local/go/bin
      ```
      On RHEL and SLE perform extra steps:
      ```shell
         cd /usr/bin
         sudo ln gcc s390x-linux-gnu-gcc
      ```
     
   * Ubuntu (18.04)
      ```shell
        sudo apt-get install -y golang
      ```        


#### 1.3) Set environment variables    

* RHEL and SLES    
   ```shell
      export GOPATH=/<source_root>/
      export PATH=$PATH:$GOPATH/bin
   ```
* Ubuntu  
   ```shell
      export GOPATH=/<source_root>/                      
      export PATH=$PATH:$GOPATH/bin:/usr/lib/go-1.9/bin   
   ```
## Step 2: Download, build and configure

#### 2.1) Download collectd exporter code and build

   ```shell
      mkdir -p $GOPATH/src/github.com/prometheus
      cd $GOPATH/src/github.com/prometheus
      git config --global url."git://github.com/".insteadOf "https://github.com/"
      git clone https://github.com/prometheus/collectd_exporter  
      cd collectd_exporter  
      git checkout v0.4.0
      make build   
   ```	
#### 2.2) Run tests (Optional)

        make test  
		
#### 2.3) Run collectd exporter   
      
        ./collectd_exporter --collectd.listen-address=":25826"

#### 2.4) Integrate collectd exporter with Prometheus and collectd (Optional)  

* Open ```http://<ip_address>:9103/metrics``` in your browser to access metrics exposed by collectd exporter.
* Follow below steps to view metrics via Prometheus:   
   * Refer [Prometheus](https://github.com/linux-on-ibm-z/docs/wiki/Building-Prometheus) recipe to build Prometheus and create `prometheus.yml` file.  
   * Edit `prometheus.yml` to append below lines before starting Prometheus.   
     ```
     scrape_configs:  
     - job_name: 'collectd'  
       scrape_interval: 15s  
       static_configs:  
         - targets: ['localhost:9103']  
     ```
   * Access the Prometheus UI and click on the Graph tab to view the data scraped by Prometheus.

* Follow below steps to setup collectd to start sending metrics to collectd exporter   
  * Install collectd   

     * RHEL :    
      ```shell
      sudo yum install -y perl-devel libcurl-devel      
      cd /<source_root>/
      wget http://collectd.org/files/collectd-5.5.1.tar.gz   
      tar -xvf collectd-5.5.1.tar.gz  
      cd collectd-5.5.1  
      ./configure
      make  
      sudo make install  
      ```          
     
     * SLES : 
      ```shell
      sudo zypper install -y perl libcurl-devel                
      cd /<source_root>/
      wget http://collectd.org/files/collectd-5.5.1.tar.gz   
      tar -xvf collectd-5.5.1.tar.gz  
      cd collectd-5.5.1  
      ./configure
      make  
      sudo make install  
      ```   

     * Ubuntu :   
      ```  
      sudo apt-get install -y collectd
      ```  

  * Configure `collectd.conf`   
     * Edit `/opt/collectd/etc/collectd.conf`(on RHEL and SLES) and `/etc/collectd/collectd.conf`(on Ubuntu) to enable network and write_http plugins
       ```   
       LoadPlugin network
       <Plugin network>
         Server "localhost" "25826"
       </Plugin>

       LoadPlugin write_http
       <Plugin write_http>
         <Node "collectd_exporter">
           URL "http://localhost:9103/collectd-post"
           Format "JSON"
           StoreRates false
         </Node>
       </Plugin>
       ```   

  * Start collectd service

     * RHEL and SLES : 
      ```
      sudo /opt/collectd/sbin/collectd &  
      ```  
     * Ubuntu :
      ```   
      sudo service collectd start
      ```

  * Restart collectd exporter service and open http://<ip_address>:9090 in your browser to access Web UI.

### References
* https://github.com/prometheus/collectd_exporter   
* https://prometheus.io/  
* https://collectd.org/