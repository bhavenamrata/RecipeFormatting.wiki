# Building Rancher 

The instructions provided below specify the steps to build Rancher version 2.1.5 on Linux on IBM Z for the following distributions:
* RHEL (7.6)
* Ubuntu (16.04)


_**General Notes:**_       
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

 
## Step 1: Install the dependencies

#### 1.1) Install Build Dependencies  

  * RHEL (7.6) 
    ```sh
    sudo yum install -y wget git tar make  
    ```
   
  * Ubuntu (16.04)
    ```sh
    sudo apt-get update
    sudo apt-get install -y  wget git tar make  
    ```  
	 
#### 1.2) Download and install Go   
  
  ```sh
	cd /<source_root>/
	wget https://storage.googleapis.com/golang/go1.10.2.linux-s390x.tar.gz
	tar -xzf go1.10.2.linux-s390x.tar.gz  
	export PATH=/<source_root>/go/bin:$PATH   
	export GOPATH=/<source_root>/  
  ```

#### 1.3) Build dapper   
	
  ```sh  
	cd /<source_root>/
	go get github.com/rancher/dapper
	cd $GOPATH/src/github.com/rancher/dapper
	git checkout v0.3.4
	./scripts/build     
  ```   
  _*Note*: Binary gets created in `$GOPATH/src/github.com/rancher/dapper/bin`. Copy it in /<source_root>/ for further use_     


#### 1.4) Building docker-machine   

* Download source code  
  ```shell  
   cd /<source_root>/   
   wget https://github.com/rancher/machine-package/archive/v0.13.0-rancher2.tar.gz  
   tar -xvzf v0.13.0-rancher2.tar.gz  
   cd machine-package-0.13.0-rancher2/  
   cp /<source_root>/dapper .    
   mv dapper .dapper     
  ```   

* Edit files as per below diff   
	
  * Dockerfile.dapper    
  ```diff   
  -ARG DAPPER_HOST_ARCH  
  +ENV ARCH s390x  
  +ENV DAPPER_HOST_ARCH s390x  
   ENV HOST_ARCH=${DAPPER_HOST_ARCH} ARCH=${DAPPER_HOST_ARCH}  
  +ENV GOLANG_ARCH_s390x=s390x  
  @@ -11,14 +11,15 @@ RUN apt-get update && \  
   ENV GOLANG_ARCH_amd64=amd64 GOLANG_ARCH_arm=armv6l GOLANG_ARCH=GOLANG_ARCH_${ARCH} \  
       GOPATH=/go PATH=/go/bin:/usr/local/go/bin:${PATH} SHELL=/bin/bash  

  -RUN wget -O - ${!DOCKER_URL} > /usr/bin/docker && chmod +x /usr/bin/docker  
  +RUN  apt-get install -y apt-transport-https  ca-certificates curl  gnupg2  software-properties-common && \  
             curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add - && \  
             apt-key fingerprint 0EBFCD88 && \  
             add-apt-repository "deb [arch=s390x] https://download.docker.com/linux/ubuntu \  
             $(lsb_release -cs) \  
             stable" && \  
             apt-get update && apt-get install docker-ce -y  
		   
  ```    

  * Makefile     
  ```diff    
  @@ -2,7 +2,8 @@ TARGETS := $(shell ls scripts)  

   .dapper:  
          @echo Downloading dapper  
  -       @curl -sL https://releases.rancher.com/dapper/latest/dapper-`uname -s`-`uname -m` > .dapper.tmp  
  +		@cp /<source_root>/dapper > .dapper.tmp  
          @@chmod +x .dapper.tmp  
          @./.dapper.tmp -v  
          @mv .dapper.tmp .dapper  
	
  ```  