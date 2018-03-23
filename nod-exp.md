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
   
   * RHEL and SLES
      
      * Refer [go](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go) recipe
     
   * Ubuntu 
      ```shell
        sudo apt-get install -y golang-1.10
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
      export PATH=$PATH:$GOPATH/bin:/usr/lib/go-1.10/bin   
   ```
## Step 2: Download, build and configure

#### 2.1) Download collectd exporter code and build

   ```shell
      mkdir -p $GOPATH/src/github.com/prometheus
      cd $GOPATH/src/github.com/prometheus
      git config --global url."git://github.com/".insteadOf "https://github.com/"
      git clone https://github.com/prometheus/node_exporter  
      cd node_exporter   
      git checkout v0.15.2  
      make build  
   ```	
#### 2.2) Run tests (Optional)

        make test  
		
#### 2.3) Run Node exporter   
      
        ./node_exporter 

#### 2.4) Integrate collectd exporter with Prometheus and collectd (Optional)  

* Open ```http://<ip_address>:9103/metrics``` in your browser to access metrics exposed by collectd exporter.
* Follow below steps to view metrics via Prometheus:   
   * Refer [Prometheus](https://github.com/linux-on-ibm-z/docs/wiki/Building-Prometheus) recipe to build Prometheus and create `prometheus.yml` file.  
   * Edit `prometheus.yml` to append below lines before starting Prometheus.   
     ```
     scrape_configs:
       - job_name: 'node'
         scrape_interval: 15s
         static_configs:
           - targets: ['localhost:9100']   
     ```
   * Access the Prometheus UI and click on the Graph tab to view the data scraped by Prometheus.

* Restart collectd exporter service and open http://<ip_address>:9090 in your browser to access Web UI.

### References
* https://github.com/prometheus/collectd_exporter   
* https://prometheus.io/  
* https://collectd.org/