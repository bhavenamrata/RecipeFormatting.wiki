# Building Rancher 

The instructions provided below specify the steps to build Rancher version 2.1.5 on Linux on IBM Z for the following distributions:
* RHEL (7.6)
* Ubuntu (16.04)


_**General Notes:**_       
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

 
## Step 1: Install the dependencies

#### 1.1) Install build dependencies  

  * RHEL (7.6) 
    ```sh
    yum install -y wget git tar make  
    ```
   
  * Ubuntu (16.04)
    ```sh
    apt-get update
    apt-get install -y  wget git tar make  
    ```  
	
  * Docker packages are provided for Ubuntu and RHEL(7.5 or higher) in their respective repositories. Instructions for installing Docker on RHEL(7.3) can be found [here](https://www.ibm.com/developerworks/linux/linux390/docker.html). You may use the same instructions for RHEL (7.6) as the binaries are expected to be compatible.More information about Docker CE can be found [here](https://docs.docker.com/install/).
	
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
  _**Note**: Binary gets created in `$GOPATH/src/github.com/rancher/dapper/bin`. Copy it in `/<source_root>/` for further use_     


#### 1.4) Build docker-machine   

* Download source code  
  ```shell  
   cd /<source_root>/   
   git clone https://github.com/rancher/machine-package.git 
   cd machine-package 
   git checkout v0.13.0-rancher2   
   cp /<source_root>/dapper .    
   mv dapper .dapper     
  ```   

* Edit files as per below diff   
	
  * Dockerfile.dapper    
  ```diff   
  @@ -1,24 +1,31 @@
   FROM ubuntu:16.04
   # FROM arm=armhf/ubuntu:16.04
  -
  -ARG DAPPER_HOST_ARCH
  +ENV ARCH s390x
  +ENV DAPPER_HOST_ARCH s390x
   ENV HOST_ARCH=${DAPPER_HOST_ARCH} ARCH=${DAPPER_HOST_ARCH}

   RUN apt-get update && \
       apt-get install -y gcc ca-certificates git wget curl vim less file && \
       rm -f /bin/sh && ln -s /bin/bash /bin/sh

  -ENV GOLANG_ARCH_amd64=amd64 GOLANG_ARCH_arm=armv6l GOLANG_ARCH=GOLANG_ARCH_${ARCH} \
  +ENV GOLANG_ARCH_amd64=amd64 GOLANG_ARCH_s390x=s390x GOLANG_ARCH_arm=armv6l GOLANG_ARCH=GOLANG_ARCH_${ARCH} \
       GOPATH=/go PATH=/go/bin:/usr/local/go/bin:${PATH} SHELL=/bin/bash

  -RUN wget -O - https://storage.googleapis.com/golang/go1.6.2.linux-${!GOLANG_ARCH}.tar.gz | tar -xzf - -C /usr/local && \
  +RUN wget -O - https://storage.googleapis.com/golang/go1.9.linux-${!GOLANG_ARCH}.tar.gz | tar -xzf - -C /usr/local && \
       go get github.com/rancher/trash && go get github.com/golang/lint/golint  
	 
  -ENV DOCKER_URL_amd64=https://get.docker.com/builds/Linux/x86_64/docker-1.10.3 \
  -    DOCKER_URL_arm=https://github.com/rancher/docker/releases/download/v1.10.3-ros1/docker-1.10.3_arm \
  -    DOCKER_URL=DOCKER_URL_${ARCH}
  -
  -RUN wget -O - ${!DOCKER_URL} > /usr/bin/docker && chmod +x /usr/bin/docker
  +RUN  apt-get install -y apt-transport-https  ca-certificates curl  gnupg2  software-properties-common && \
  +           curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add - && \
  +           apt-key fingerprint 0EBFCD88 && \
  +           add-apt-repository "deb [arch=s390x] https://download.docker.com/linux/ubuntu \
  +           $(lsb_release -cs) \
  +           stable" && \
  +           apt-get update && apt-get install docker-ce -y

   ENV DAPPER_SOURCE /source
   ENV DAPPER_OUTPUT ./bin ./dist 	 
	
  ```    

  * Makefile     
  ```diff    
  @@ -2,7 +2,8 @@ TARGETS := $(shell ls scripts)  

  - .dapper:  
  -       @echo Downloading dapper  
  -       @curl -sL https://releases.rancher.com/dapper/latest/dapper-`uname -s`-`uname -m` > .dapper.tmp   
  -       @@chmod +x .dapper.tmp  
  -       @./.dapper.tmp -v  
  -       @mv .dapper.tmp .dapper  
	
  ```  
	
  * scripts/package	
  ```diff   
  @@ -48,9 +48,9 @@ function build_machine_binary() {
       cd $BASEDIR
   }

  -build_machine_binary 'https://github.com/rancher/machine' 'v0.13.0-rancher2'
  +build_machine_binary 'https://github.com/rancher/machine' 'v0.15.0-rancher2'

  -download_binary_unzip 'packet-driver.zip' '2cd0b9614ab448b61b1bf73ef4738ab5' 'https://github.com/packethost/docker-machine-driver-packet/releases/download/v0.1.4/docker-machine-driver-packet_linux-amd64.zip'

   mkdir -p $BASEDIR/dist/artifacts 		
  ```
	

* Build docker-machine     
  ```sh 
  make   
  ```
  _**Note**: docker-machine binary gets generated in `/<source_root>/machine-package/bin` folder. Copy it to `/<source_root>/`._
	
	
#### 1.5) Build docker-machine-driver-packet  
  
  ```sh   
  cd $GOPATH   
  go get -u github.com/packethost/docker-machine-driver-packet
  cd src/github.com/packethost/docker-machine-driver-packet/
  make
  ```
  
  _**Note**: docker-machine-driver-packet binary gets generated in `/<source_root>/src/github.com/packethost/docker-machine-driver-packet/bin/docker-machine-driver-packet/` folder. Copy it to `/<source_root>/`._	
	
	
#### 1.6) Build Telemetry   
	
* Download source code  
  ```sh  
  cd /<source_root>/
  git clone https://github.com/rancher/telemetry.git
  cd telemetry/
  git checkout v0.5.2
  cp /<source_root>/dapper .    
  mv dapper .dapper     
  ```
  
* Edit below files  

  * Dockerfile.dapper  
  ```diff  
  @@ -1,7 +1,9 @@
  FROM ubuntu:16.04
  # FROM arm=armhf/ubuntu:16.04
  -
  -ARG DAPPER_HOST_ARCH
  +ENV ARCH s390x
  +ENV DAPPER_HOST_ARCH s390x
  +ENV GOLANG_ARCH_s390x=s390x
  +#ARG DAPPER_HOST_ARCH
  ENV HOST_ARCH=${DAPPER_HOST_ARCH} ARCH=${DAPPER_HOST_ARCH}

  RUN apt-get update && \
  @@ -14,11 +16,18 @@ ENV GOLANG_ARCH_amd64=amd64 GOLANG_ARCH_arm=armv6l GOLANG_ARCH=GOLANG_ARCH_${ARC
  RUN wget -O - https://storage.googleapis.com/golang/go1.9.2.linux-${!GOLANG_ARCH}.tar.gz | tar -xzf - -C /usr/local && \
      go get github.com/rancher/trash && go get github.com/golang/lint/golint

  -ENV DOCKER_URL_amd64=https://get.docker.com/builds/Linux/x86_64/docker-1.10.3 \
  -    DOCKER_URL_arm=https://github.com/rancher/docker/releases/download/v1.10.3-ros1/docker-1.10.3_arm \
  -    DOCKER_URL=DOCKER_URL_${ARCH}
  -
  -RUN wget -O - ${!DOCKER_URL} > /usr/bin/docker && chmod +x /usr/bin/docker
  +RUN  apt-get install -y apt-transport-https  ca-certificates curl  gnupg2  software-properties-common && \
  +    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add - && \
  +    apt-key fingerprint 0EBFCD88 && \
  +    add-apt-repository "deb [arch=s390x] https://download.docker.com/linux/ubuntu \
  +    $(lsb_release -cs) \
  +    stable" && \
  +    apt-get update && apt-get install docker-ce -y

  ENV DAPPER_ENV REPO TAG DRONE_TAG
  ENV DAPPER_SOURCE /go/src/github.com/rancher/telemetry/
  ```
  
  * Makefile
  ```diff  
  @@ -2,7 +2,8 @@ TARGETS := $(shell ls scripts)  

  - .dapper:  
  -       @echo Downloading dapper  
  -       @curl -sL https://releases.rancher.com/dapper/latest/dapper-`uname -s`-`uname -m` > .dapper.tmp   
  -       @@chmod +x .dapper.tmp  
  -       @./.dapper.tmp -v  
  -       @mv .dapper.tmp .dapper  
  ```
		
		
  * scripts/version  
  ```diff   
  @@ -1,11 +1,11 @@
  #!/bin/bash

  -if [ -n "$(git status --porcelain --untracked-files=no)" ]; then
  -    DIRTY="-dirty"
  -fi

  COMMIT=$(git rev-parse --short HEAD)
  -GIT_TAG=${DRONE_TAG:-$(git tag -l --contains HEAD | head -n 1)}
  +GIT_TAG=v0.5.2

  if [[ -z "$DIRTY" && -n "$GIT_TAG" ]]; then
      VERSION=$GIT_TAG	
  ```

* Build Telemetry   
  ```sh  
  make  
  ```
  _**Note**: The Telemetry binary would be generated in `bin` folder. Copy it to `/<source_root>/`._   
	

	
## Step 2: Build Rancher          

#### 2.1) Download source code   
  ```sh   
  cd /<source_root>/
  git clone https://github.com/rancher/rancher.git  
  cd rancher/  
  git checkout v2.1.5  
  cp /<source_root>/dapper .    
  mv dapper .dapper  
  cp /<source_root>/docker-machine .
  cp /<source_root>/docker-machine-driver-packet .
  cp /<source_root>/telemetry ./package  
  ```  
   
#### 2.2) Edit below files  

* Edit Dockerfile.dapper  

  ```diff  
  @@ -1,30 +1,37 @@
  FROM ubuntu:18.04
  # FROM arm=armhf/ubuntu:16.04
  -
  -ARG DAPPER_HOST_ARCH
  +ENV ARCH s390x
  +ENV DAPPER_HOST_ARCH s390x
  ENV HOST_ARCH=${DAPPER_HOST_ARCH} ARCH=${DAPPER_HOST_ARCH}
  ENV CATTLE_HELM_VERSION v2.10.0-rancher5

  RUN apt-get update && \
  -    apt-get install -y gcc ca-certificates git wget curl vim less file xz-utils unzip && \
  -    curl -sLf https://github.com/rancher/machine-package/releases/download/v0.13.0-rancher2/docker-machine.tar.gz | tar xvzf - -C /usr/bin && \
  -    rm -f /bin/sh && ln -s /bin/bash /bin/sh
  +    apt-get install -y gcc ca-certificates git wget curl vim less file xz-utils unzip
  +COPY docker-machine /usr/bin/docker-machine
  +COPY docker-machine-driver-packet /usr/bin/docker-machine-driver-packet

  -ENV GOLANG_ARCH_amd64=amd64 GOLANG_ARCH_arm=armv6l GOLANG_ARCH=GOLANG_ARCH_${ARCH} \
  +ENV GOLANG_ARCH_amd64=amd64 GOLANG_ARCH_s390x=s390x GOLANG_ARCH_arm=armv6l GOLANG_ARCH=GOLANG_ARCH_${ARCH} \
    GOPATH=/go PATH=/go/bin:/usr/local/go/bin:${PATH} SHELL=/bin/bash
  -RUN wget -O - https://storage.googleapis.com/golang/go1.11.linux-${!GOLANG_ARCH}.tar.gz | tar -xzf - -C /usr/local && \
  +RUN wget -O - https://storage.googleapis.com/golang/go1.11.linux-s390x.tar.gz | tar -xzf - -C /usr/local && \
    go get github.com/rancher/trash && go get golang.org/x/lint/golint

  -ENV DOCKER_URL_amd64=https://get.docker.com/builds/Linux/x86_64/docker-1.10.3 \
  -    DOCKER_URL_arm=https://github.com/rancher/docker/releases/download/v1.10.3-ros1/docker-1.10.3_arm \
  -    DOCKER_URL=DOCKER_URL_${ARCH}

  -RUN curl -sLf https://github.com/rancher/helm/releases/download/${CATTLE_HELM_VERSION}/helm > /usr/bin/helm && \
  -    curl -sLf https://github.com/rancher/helm/releases/download/${CATTLE_HELM_VERSION}/tiller > /usr/bin/tiller && \
  -    chmod +x /usr/bin/helm /usr/bin/tiller
  
  -RUN wget -O - ${!DOCKER_URL} > /usr/bin/docker && chmod +x /usr/bin/docker

  +RUN wget https://storage.googleapis.com/kubernetes-helm/helm-v2.12.3-linux-s390x.tar.gz && \
  +        tar -xvzf helm-v2.12.3-linux-s390x.tar.gz && \
  +        cd linux-s390x/ && cp ./helm /usr/bin/helm  && \
  +        cp ./tiller /usr/bin/tiller && \
  +        chmod +x /usr/bin/helm /usr/bin/tiller
  +RUN  apt-get install -y apt-transport-https  ca-certificates curl  gnupg2  software-properties-common && \
  +    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add - && \
  +    apt-key fingerprint 0EBFCD88 && \
  +    add-apt-repository "deb [arch=s390x] https://download.docker.com/linux/ubuntu \
  +    $(lsb_release -cs) \
  +    stable" && \
  +    apt-get update && apt-get install docker-ce -y

  RUN apt-get update && \
      apt-get install -y tox
  @@ -35,6 +42,7 @@ ENV DAPPER_OUTPUT ./bin ./dist
  ENV DAPPER_DOCKER_SOCKET true
  ENV TRASH_CACHE ${DAPPER_SOURCE}/.trash-cache
  ENV HOME ${DAPPER_SOURCE}
  +ENV ETCD_UNSUPPORTED_ARCH=s390x
  WORKDIR ${DAPPER_SOURCE}

  ENTRYPOINT ["./scripts/entry"]
  ```  
  
* Makefile   
  ```diff   
  @@ -2,7 +2,8 @@ TARGETS := $(shell ls scripts)  

  - .dapper:  
  -       @echo Downloading dapper  
  -       @curl -sL https://releases.rancher.com/dapper/latest/dapper-`uname -s`-`uname -m` > .dapper.tmp   
  -       @@chmod +x .dapper.tmp  
  -       @./.dapper.tmp -v  
  -       @mv .dapper.tmp .dapper  
  ```   	 
	

* package/Dockerfile   

  ```diff   
  @@ -1,5 +1,5 @@
   FROM ubuntu:18.04
  -RUN apt-get update && apt-get install -y git curl ca-certificates unzip xz-utils && \
  +RUN apt-get update && apt-get install -y git curl ca-certificates unzip xz-utils wget && \
       useradd rancher && \
       mkdir -p /var/lib/rancher/etcd /var/lib/cattle && \
       chown -R rancher /var/lib/rancher /var/lib/cattle /usr/local/bin
  @@ -16,14 +16,15 @@ ENV LOGLEVEL_VERSION v0.1
   ENV TINI_VERSION v0.18.0
   ENV TELEMETRY_VERSION v0.5.1

  -RUN curl -sLf https://github.com/rancher/machine-package/releases/download/${CATTLE_MACHINE_VERSION}/docker-machine.tar.gz | tar xvzf - -C /usr/bin && \
  -    curl -sLf https://github.com/rancher/loglevel/releases/download/${LOGLEVEL_VERSION}/loglevel-amd64-${LOGLEVEL_VERSION}.tar.gz | tar xvzf - -C /usr/bin
  +COPY telemetry /usr/bin/telemetry
  +#COPY docker-machine /usr/bin/docker-machine

  -RUN curl -sLf https://github.com/krallin/tini/releases/download/${TINI_VERSION}/tini > /usr/bin/tini && \
  -    curl -sLf https://github.com/rancher/helm/releases/download/${CATTLE_HELM_VERSION}/helm > /usr/bin/helm && \
  -    curl -sLf https://github.com/rancher/helm/releases/download/${CATTLE_HELM_VERSION}/tiller > /usr/bin/tiller && \
  -    curl -sLf https://github.com/rancher/telemetry/releases/download/${TELEMETRY_VERSION}/telemetry > /usr/bin/telemetry && \
  -    chmod +x /usr/bin/helm /usr/bin/tini /usr/bin/telemetry /usr/bin/tiller
  +RUN curl -sLf https://github.com/krallin/tini/releases/download/${TINI_VERSION}/tini-static-s390x > /usr/bin/tini && \
  +    wget https://storage.googleapis.com/kubernetes-helm/helm-v2.12.3-linux-s390x.tar.gz && \
  +    tar -xvzf helm-v2.12.3-linux-s390x.tar.gz && \
  +    cd linux-s390x/ && cp ./helm /usr/bin/helm  && \
  +    cp ./tiller /usr/bin/tiller && \
  +    chmod +x /usr/bin/tini /usr/bin/helm /usr/bin/tiller

   ENV CATTLE_UI_PATH /usr/share/rancher/ui
   ENV CATTLE_UI_VERSION 2.1.19
  @@ -59,7 +60,7 @@ RUN chmod +x /usr/bin/entrypoint.sh
   ENV CATTLE_AGENT_IMAGE rancher/rancher-agent:${VERSION}
   ENV CATTLE_WINDOWS_AGENT_IMAGE rancher/rancher-agent:${VERSION}-nanoserver-1803
   ENV CATTLE_SERVER_IMAGE rancher/rancher
  -
  +ENV ETCD_UNSUPPORTED_ARCH=s390x
   ENV SSL_CERT_DIR /etc/rancher/ssl
   VOLUME /var/lib/rancher  
  ```  
  
* scripts/ci   
  ```diff   
  @@ -5,5 +5,5 @@ cd $(dirname $0)

   ./validate
   ./build
  -./test
  +#./test
   ./package
  ```   	   
   
#### 2.3) Build Rancher   

  ```shell  
  make  
  ```  
  _**Note**: `rancher/rancher:dev` and `rancher/rancher-agent:dev` docker images will be generated after this step._ 
  
  
#### 2.4) Starting Rancher server  

* Create a container  
  ```shell 
  docker run -d --restart=unless-stopped -p 80:80 -p 443:443 rancher/rancher:dev    
  ```

* View UI on browser at https://<VM_IP>:443    


## References:
*  https://github.com/rancher/rancher
*  https://rancher.com/

