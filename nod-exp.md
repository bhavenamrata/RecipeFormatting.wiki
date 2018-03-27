# Building Node exporter  

Below versions of Node exporter are available in respective distributions at the time of creation of these build instructions:

* Ubuntu 16.04 has `0.11.0`
* Ubuntu 17.10 has `0.14.0`
* Ubuntu 18.04 has `0.15.2`

The instructions provided below specify the steps to build [Node exporter](https://github.com/prometheus/node_exporter) version 0.15.2 on Linux on IBM Z for the following distributions:
*	RHEL (7.3, 7.4)   
*	SLES (12 SP2, 12 SP3) 
*	Ubuntu (16.04, 17.10)  


_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Install dependencies

#### 1.1) Install dependencies 
* RHEL (7.3, 7.4)   

        sudo yum install -y make cmake gcc wget tar git glibc-static  

* SLES (12 SP2, 12 SP3)   
        
        sudo zypper install -y make cmake gcc gcc-c++ wget tar git glibc-static    

* Ubuntu (16.04, 17.10)   

        sudo apt-get install -y make cmake gcc g++ wget tar git  

#### 1.2) Other dependencies  
* Go
   
   * RHEL and SLES
     ```shell
       cd /<source_root>/  
       wget https://storage.googleapis.com/golang/go1.10.linux-s390x.tar.gz 
       chmod ugo+r go1.10.linux-s390x.tar.gz  
       sudo tar -C /usr/local -xzf go1.10.linux-s390x.tar.gz   
       export PATH=$PATH:/usr/local/go/bin  
     ``` 
     `cd` to the directory where `gcc` is installed, usually `/usr/bin`, then execute
     ```
       sudo ln gcc s390x-linux-gnu-gcc   
     ```     
     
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

#### 2.1) Download Node exporter code and build

   ```shell
      mkdir -p $GOPATH/src/github.com/prometheus
      cd $GOPATH/src/github.com/prometheus  
      git clone https://github.com/prometheus/node_exporter    
      cd node_exporter   
      git checkout v0.15.2  
      make build  
   ```	
#### 2.2) Run tests (Optional)

        make test  
		
#### 2.3) Run Node exporter   
      
        ./node_exporter 

#### 2.4) Integrate Node exporter with Prometheus (Optional)  

* Open ```http://<ip_address>:9100/metrics``` in your browser to access metrics exposed by Node exporter.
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

### References
* https://github.com/prometheus/node_exporter   
* https://prometheus.io/  