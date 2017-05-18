# Building Prometheus 
The instructions provided below specify the steps to build [Prometheus](https://prometheus.io/) version 1.6.2  on the IBM z Systems for following distributions:  
*	RHEL (6.9, 7.1, 7.2, 7.3)   
*	SLES (11 SP4, 12, 12 SP1, 12 SP2) 
*	Ubuntu (16.04, 16.10)  


_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Install dependencies

#### 1.1) Install packages
* RHEL (6.9, 7.1, 7.2, 7.3)   

        sudo yum install -y make cmake gcc wget tar git  
        
* SLES (11 SP4, 12, 12 SP1, 12 SP2)   
        
        sudo zypper install -y make cmake gcc gcc-c++ wget tar git    

* Ubuntu (16.04, 16.10)   

        sudo apt-get install -y make cmake gcc g++ wget tar git  
   
#### 1.2) Set environment variables   

        export GOPATH=/<source_root>/
        export PATH=$PATH:$GOPATH/bin:$HOME/go/bin
    

#### 1.3) Setup Go v1.8       
        
        cd /<source_root>/
        wget https://storage.googleapis.com/golang/go1.8.1.linux-s390x.tar.gz
        chmod ugo+r go1.8.1.linux-s390x.tar.gz
        sudo tar -C /usr/local -xzf go1.8.1.linux-s390x.tar.gz
        export PATH=/usr/local/go/bin:$PATH    

* For RHEL and SLES, enter the directory where GCC is installed, usually `/usr/bin` and execute
  
        sudo ln gcc s390x-linux-gnu-gcc   

* Check `go version`, it should print : 

        go version go1.8.1 linux/s390x
 

#### 1.4) Setup GCC v4.8.5 on SLES 11 SP4  
* SLES 11 SP4 has GCC version 4.3.4 which doesn't support `z196` as a processor type for the `-march` compiler option and throws build error `unrecognized command line option "-march=z196"`

* Upgrade GCC version using below steps:
   
        sudo zypper install -y gcc48 gcc48-c++
        cd /usr/bin
        sudo ln -sf gcc-4.8 gcc
        sudo ln -sf gcc-4.8 s390x-linux-gnu-gcc   

* Running `gcc -v` should show version 4.8.5.

## Step 2: Download, build and configure setup

#### 2.1) Download Prometheus code and run build

        mkdir -p $GOPATH/src/github.com/prometheus
        cd $GOPATH/src/github.com/prometheus
        git clone https://github.com/prometheus/prometheus.git
        cd prometheus
        git checkout v1.6.2
        make build

#### 2.2) Configure and run Prometheus  
    
* Create a `prometheus.yml` config file with below content:

```shell
global:
  scrape_interval:     15s # By default, scrape targets every 15 seconds.

  # Attach these labels to any time series or alerts when communicating with
  # external systems (federation, remote storage, Alertmanager).
  external_labels:
    monitor: 'codelab-monitor'

# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: 'prometheus'

    # Override the global default and scrape targets from this job every 5 seconds.
    scrape_interval: 5s

    static_configs:
      - targets: ['localhost:9090']
```

* Start Prometheus:

        ./prometheus -config.file=prometheus.yml


#### 2.3) Access Prometheus on browser
 
* Open ```http://<ip_address>:9090``` in your browser to access Web UI.  



#### 2.4) Run tests (Optional)

        make test

### References
* https://prometheus.io/docs/introduction/getting_started/
* https://github.com/prometheus/prometheus/tree/v1.6.2