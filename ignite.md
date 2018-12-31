# Building Apache Ignite 

The instructions provided below specify the steps to build Apache Ignite version 2.7.0 on Linux on IBM Z for the following distributions:
* RHEL (6.10, 7.4, 7.5, 7.6)
* SLES (12 SP3, 15)
* Ubuntu (16.04, 18.04)

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._     
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


### Step 1: Build using script

If you want to build Apache Ignite using manual steps, go to STEP 2.

Use the following commands to build Apache Ignite using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Apache-Ignite). Please make sure you have wget installed.
    
```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/cAdvisor/build_cadvisor.sh

# Build cAdvisor
bash build_cadvisor.sh   [Provide -t option for executing build with tests]

```	
	
If the build completes successfully, go to STEP 9. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.
	 
### Step 2: Install the dependencies

  2.1) Install Build Dependencies  

  * RHEL (7.4, 7.5, 7.6) 
    ```sh
    sudo yum install -y wget git tar zip unzip
    ```

  * SLES (12 SP3, 15)
    ```sh
    sudo zypper install -y git wget tar zip unzip
    ```
    
  * Ubuntu (16.04, 18.04)
    ```sh
    sudo apt-get update
    sudo apt-get install -y maven wget git tar zip unzip
    ```
 
  2.2) Download and install maven (for RHEL and SLES )

  ```sh
    cd /<source_root>/
    wget https://archive.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
    tar zxf apache-maven-3.3.9-bin.tar.gz
    export PATH=/<source_root>/apache-maven-3.3.9/bin:$PATH
  ```

  2.3) Download and install AdoptOpenJDK 8 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=openj9#s390x_linux)  
      _**Note:** At the time of creation of these build instructions Elasticsearch was verified with AdoptOpenJDK version (build 11+28) ._

  2.4) Build and install gcc 6.3.0 (for RHEL only)
  ```sh
    cd /<source_root>/
    sudo yum install -y wget tar make flex gcc gcc-c++ gcc-devel.s390 binutils-devel bzip2
    wget ftp://gcc.gnu.org/pub/gcc/releases/gcc-6.3.0/gcc-6.3.0.tar.gz  
    tar -xvzf gcc-6.3.0.tar.gz  
    cd gcc-6.3.0/  
    ./contrib/download_prerequisites  

    cd /<source_root>/  
    mkdir gcc_build  
    cd gcc_build/  
    ../gcc-6.3.0/configure --prefix="/opt/gcc" --enable-shared --with-system-zlib --enable-threads=posix --enable-__cxa_atexit --enable-checking --enable-gnu-indirect-function --enable-languages="c,c++" --disable-bootstrap --disable-multilib
  ```
  _**Note:** By changing the prefix, you can specify a different installation directory. Make sure to use the same directory in below commands_  
   

  ```sh
    make  
    sudo make install  
    export PATH=/opt/gcc/bin:$PATH  

    sudo ln -sf /opt/gcc/bin/gcc /usr/bin/gcc
    export C_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/6.3.0/include  
    export CPLUS_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/6.3.0/include  
    sudo ln -sf /opt/gcc/lib64/libstdc++.so.6 /lib64/libstdc++.so.6  
  ```

### Step 3: Download the Apache Ignite source code  
  ```sh
  cd /<source_root>/
  wget https://mirrors.wuchna.com/apachemirror//ignite/2.7.0/apache-ignite-2.7.0-src.zip 
  unzip -q apache-ignite-2.7.0-src.zip   
  ```

### Step 4: Install following jars manually   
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

### Step 5: Build the package without running tests   
  ```sh  
  cd /<source_root>/apache-ignite-2.7.0-src  
  mvn clean package -DskipTests  
  ```
	
### Step 6: Run basic test suite (Optional)  
  ```sh
  cd /<source_root>/apache-ignite-2.7.0-src   
  mvn surefire:test -pl :ignite-core -am -Dmaven.test.failure.ignore=true -DfailIfNoTests=false -Dtest=IgniteBasicTestSuite -Dmaven.javadoc.skip=true    
  ```

  _**Notes:**_  
  *   
     


### Step 7: Run Apache Ignite  
  ```sh
  
  ```

	
#### References:
* https://ignite.apache.org/  
* https://github.com/apache/ignite
