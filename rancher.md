# Building Rancher 

The instructions provided below specify the steps to build Rancher version 2.1.5 on Linux on IBM Z for the following distributions:
* RHEL (7.6)
* Ubuntu (16.04)


_**General Notes:**_       
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

 
### Step 1: Install the dependencies

  1.1) Install Build Dependencies  

  * RHEL (7.6) 
    ```sh
    sudo yum install -y wget git tar make  
    ```
   
  * Ubuntu (16.04)
    ```sh
    sudo apt-get update
    sudo apt-get install -y  wget git tar make  
    ```  
	 
  1.2) Download and install Go   
  
  ```sh
	cd /<source_root>/
	wget https://storage.googleapis.com/golang/go1.10.2.linux-s390x.tar.gz
	tar -xzf go1.10.2.linux-s390x.tar.gz  
	export PATH=/<source_root>/go/bin:$PATH   
	export GOPATH=/<source_root>/  
  ```

  1.3) Build dapper   
	
  ```sh  
	cd /<source_root>/
	go get github.com/rancher/dapper
	cd $GOPATH/src/github.com/rancher/dapper
	git checkout v0.3.4
	./scripts/build     
  ```   
  _*Note*: Binary gets created in `$GOPATH/src/github.com/rancher/dapper/bin`. Copy it in /<source_root>/ for further use_     


  1.4) Building docker-machine   

  * Download source code  
	```sh  
		cd /<source_root>/  
		wget https://github.com/rancher/machine-package/archive/v0.13.0-rancher2.tar.gz  
		tar -xvzf v0.13.0-rancher2.tar.gz  
		cd machine-package-0.13.0-rancher2/  
		cp /<source_root>/dapper .    
		mv dapper .dapper     
	```   

  * Edit files as per below diff   
	
	*  Dockerfile.dapper    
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
	
			* scripts/package	
			```diff   
@@ -48,7 +48,8 @@ function build_machine_binary() {
     cd $BASEDIR
 }

-build_machine_binary 'https://github.com/rancher/machine' 'v0.13.0-rancher2'
+build_machine_binary 'https://github.com/rancher/machine' 'v0.15.0-rancher2'

#download_binary_unzip 'packet-driver.zip' '2cd0b9614ab448b61b1bf73ef4738ab5' 'https://github.com/packethost/docker-machine-driver-packet/		
		
			```
	

		* Build docker-machine binary  
			```sh 
			make   
			```

			Note: docker-machine binary gets generated in `/<source_root>/machine-package-0.13.0-rancher2/bin` folder. Copy it to /<source_root>/.
	
	
	1.5) Building docker-machine-driver-packet
	
		```sh   
		go get -u github.com/packethost/docker-machine-driver-packet
		cd go/src/github.com/packethost/docker-machine-driver-packet/
		make
		```
	
		Note: docker-machine-driver-packet binary gets generated in `/<source_root>/src/github.com/packethost/docker-machine-driver-packet/docker-machine-driver-packet/` folder. Copy it to /<source_root>/.	
	
	
	1.6) Building Telemetry   
	
		* Download source code  
			```sh  
			git clone https://github.com/rancher/telemetry.git
			cd telemetry/
			git checkout v0.5.2
			cp /<source_root>/dapper .
			```
			
		* Edit below files  
		
			* Dockerfile.dapper  
			```diff  
ENV ARCH s390x
ENV DAPPER_HOST_ARCH s390x
ENV GOLANG_ARCH_s390x=s390x

RUN  apt-get install -y apt-transport-https  ca-certificates curl  gnupg2  software-properties-common && \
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
		
		
			* scripts/version  
			```diff   
+#if [ -n "$(git status --porcelain --untracked-files=no)" ]; then
+#   DIRTY="-dirty"
+#fi		
	
+GIT_TAG=v0.5.2	
			```
		
			* Build Telemetry   
				```sh  
				make  
				```
	
			Note: The telemetry binary would be generated in `bin` folder. Copy it to /<source_root>/.   
	

	
### Step 2: Build Rancher          

	2.1) Download source code   
	   ```sh   
		 cd /<source_root>/
		 git clone https://github.com/rancher/rancher.git  
		 cd rancher/  
		 git checkout v2.1.5  
	   ```  
   
	2.2) Edit below files  

		* Edit Dockerfile.dapper  

  ```diff  
@@ -1,8 +1,10 @@
 FROM ubuntu:18.04
 # FROM arm=armhf/ubuntu:16.04
-
-ARG DAPPER_HOST_ARCH
+ENV ARCH s390x
+ENV DAPPER_HOST_ARCH s390x
 ENV HOST_ARCH=${DAPPER_HOST_ARCH} ARCH=${DAPPER_HOST_ARCH}
+ENV GOLANG_ARCH_s390x=s390x
+ENV ETCD_UNSUPPORTED_ARCH=s390x
 ENV CATTLE_HELM_VERSION v2.10.0-rancher5

 RUN apt-get update && \
@@ -13,18 +15,30 @@ RUN apt-get update && \
 ENV GOLANG_ARCH_amd64=amd64 GOLANG_ARCH_arm=armv6l GOLANG_ARCH=GOLANG_ARCH_${ARCH} \
     GOPATH=/go PATH=/go/bin:/usr/local/go/bin:${PATH} SHELL=/bin/bash

-RUN wget -O - https://storage.googleapis.com/golang/go1.11.linux-${!GOLANG_ARCH}.tar.gz | tar -xzf - -C /usr/local && \
+RUN wget -O - https://storage.googleapis.com/golang/go1.11.linux-s390x.tar.gz | tar -xzf - -C /usr/local && \
     go get github.com/rancher/trash && go get golang.org/x/lint/golint

 ENV DOCKER_URL_amd64=https://get.docker.com/builds/Linux/x86_64/docker-1.10.3 \
     DOCKER_URL_arm=https://github.com/rancher/docker/releases/download/v1.10.3-ros1/docker-1.10.3_arm \
     DOCKER_URL=DOCKER_URL_${ARCH}

-RUN curl -sLf https://github.com/rancher/helm/releases/download/${CATTLE_HELM_VERSION}/helm > /usr/bin/helm && \
-    curl -sLf https://github.com/rancher/helm/releases/download/${CATTLE_HELM_VERSION}/tiller > /usr/bin/tiller && \
-    chmod +x /usr/bin/helm /usr/bin/tiller
-
-RUN wget -O - ${!DOCKER_URL} > /usr/bin/docker && chmod +x /usr/bin/docker
+RUN wget https://storage.googleapis.com/kubernetes-helm/helm-v2.12.3-linux-s390x.tar.gz && \
+        tar -xvzf helm-v2.12.3-linux-s390x.tar.gz && \
+        cd linux-s390x/ && cp ./helm /usr/bin/helm  && \
+        cp ./tiller /usr/bin/tiller && \
+        chmod +x /usr/bin/helm /usr/bin/tiller
+
+RUN  apt-get install -y gnupg gnupg2  gnupg1  apt-transport-https  ca-certificates curl  gnupg2  software-properties-common && \
+         curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add - && \
+          apt-key fingerprint 0EBFCD88 && \
+         add-apt-repository "deb [arch=s390x] https://download.docker.com/linux/ubuntu \
+         $(lsb_release -cs) \
+         stable" && \
+         apt-get update && apt-get install docker-ce -y
  ```  
  
  
  
		* Makefile  
  
  ```diff  
@@ -2,7 +2,8 @@ TARGETS := $(shell ls scripts)

 .dapper:
        @echo Downloading dapper
-       @curl -sL https://releases.rancher.com/dapper/latest/dapper-`uname -s`-`uname -m` > .dapper.tmp
+       @cp /<source_root>/dapper > .dapper.tmp
        @@chmod +x .dapper.tmp
        @./.dapper.tmp -v
        @mv .dapper.tmp .dapper
		
  ```  	
		

		* package/Dockerfile   
		
  ```diff   
@@ -15,11 +15,14 @@ ENV CATTLE_MACHINE_VERSION v0.15.0-rancher1-1
 ENV LOGLEVEL_VERSION v0.1
 ENV TINI_VERSION v0.18.0
 ENV TELEMETRY_VERSION v0.5.1
+ENV ETCD_UNSUPPORTED_ARCH=s390x

 RUN curl -sLf https://github.com/rancher/machine-package/releases/download/${CATTLE_MACHINE_VERSION}/docker-machine.tar.gz | tar xvzf - -C /usr/bin && \
     curl -sLf https://github.com/rancher/loglevel/releases/download/${LOGLEVEL_VERSION}/loglevel-amd64-${LOGLEVEL_VERSION}.tar.gz | tar xvzf - -C /usr/bin

-RUN curl -sLf https://github.com/krallin/tini/releases/download/${TINI_VERSION}/tini > /usr/bin/tini && \
+RUN curl -sLf https://github.com/krallin/tini/releases/download/${TINI_VERSION}/tini-static-s390x > /usr/bin/tini && \
  ```
     	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	

### Step 3: Build Apache Ignite     

  * Install following jars manually   
  ```sh
  cd /tmp
  wget http://clojars.org/repo/ring-cors/ring-cors/0.1.5/ring-cors-0.1.5.jar
  cd /<source_root>/apache-ignite-2.7.0-src
  mvn install:install-file -Dfile=/tmp/ring-cors-0.1.5.jar -DgroupId=ring-cors -DartifactId=ring-cors -Dversion=0.1.5 -Dpackaging=jar

  cd /tmp
  wget http://central.maven.org/maven2/net/minidev/json-smart/2.3/json-smart-2.3.jar
  cd /<source_root>/apache-ignite-2.7.0-src
  mvn install:install-file -Dfile=/tmp/json-smart-2.3.jar -DgroupId=net.minidev -DartifactId=json-smart -Dversion=2.3-SNAPSHOT -Dpackaging=jar
  ```
  
  * Build the package without running tests
  ```sh  
  cd /<source_root>/apache-ignite-2.7.0-src  
  mvn clean package -DskipTests  
  ```
	
### Step 4: Run basic test suite (Optional)  
  ```sh
  cd /<source_root>/apache-ignite-2.7.0-src   
  mvn surefire:test -pl :ignite-core -am -Dmaven.test.failure.ignore=true -DfailIfNoTests=false -Dtest=IgniteBasicTestSuite -Dmaven.javadoc.skip=true    
  ```

  _**Note:** `GridMessageCollectionTest.testMarshal->doTestMarshal` failure can be ignored as per `https://issues.apache.org/jira/browse/IGNITE-10806`_
    
### Step 5: Start the server  
  ```sh
  cd /<source_root>/apache-ignite-2.7.0-src     
  bin/ignite.sh  
  ```


#### References:
* https://ignite.apache.org/  
* https://github.com/apache/ignite  
* https://apacheignite.readme.io/docs/getting-started  
