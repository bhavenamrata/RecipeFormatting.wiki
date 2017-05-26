<!---PACKAGE:Beats--->
<!---DISTRO:SLES 12.x:5.x--->
<!---DISTRO:RHEL 7.x:5.x--->
<!---DISTRO:Ubuntu 16.x:5.x--->

# Building Beats

Beats 5.2.1 can be built and tested on IBM z Systems for following distributions:
* RHEL (7.1, 7.2, 7.3 )
* SLES (12, 12 SP1, 12 SP2) 
* Ubuntu (16.04, 16.10 )

_**General Notes:**_  

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


### Prerequisites 
 
* Go 1.7.1 (RHEL (7.1, 7.2, 7.3) , SLES (12, 12 SP1, 12 SP2) and Ubuntu (16.04, 16.10))

       -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go-1.7).

* Docker >=1.10.0 (RHEL (7.1, 7.2, 7.3) , SLES (12, 12 SP1, 12 SP2) ) 
       
       -- Instructions for building Docker can be found [here](http://www.ibm.com/developerworks/linux/linux390/docker.html).

* Python >=2.7.13 (RHEL (7.1, 7.2, 7.3) , SLES (12, 12 SP1, 12 SP2))
 
      -- Instructions for building Python can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-2.7.x).

* Docker-Compose >= 1.7.0  (RHEL (7.1, 7.2, 7.3) , SLES (12, 12 SP1, 12 SP2) and Ubuntu (16.04, 16.10))

      -- Instructions for building Docker-Compose can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Docker-Compose).
 

### Step 1 : Install the Dependencies 

* RHEL (7.1, 7.2, 7.3)

    ```
    sudo yum install -y git make wget tar gcc libpcap.s390x libpcap-devel.s390x  python-setuptools openssl openssl-devel pyOpenSSL
    ```
   * Install virtualenv for Python
   ``` 
   sudo easy_install pip
   sudo pip install virtualenv 
   ````  
  
* SLES (12, 12 SP1, 12 SP2)

    ```
    sudo zypper install -y git make wget tar gcc libpcap.s390x libpcap-devel.s390x  python-setuptools git python-xml python-devel python-cffi openssl-devel libffi-devel
    ```
   * Install virtualenv for Python
   ``` 
   sudo easy_install pip
   sudo pip install virtualenv 
   ````    

* Ubuntu (16.04, 16.10)

    ```
    sudo apt-get update
    sudo apt-get install -y git make wget tar gcc docker python python-setuptools libcap-dev libpcap0.8-dev openssl libssh-dev python python-openssl 
    ```
   * Install virtualenv for Python
   ``` 
   sudo easy_install pip
   sudo pip install virtualenv 
   ```` 

### Step 2 : Build and Install Beats 
  ```
    export GOPATH=$HOME
    mkdir -p $GOPATH/src/github.com/elastic
    cd $GOPATH/src/github.com/elastic
    git clone https://github.com/elastic/beats.git
    cd beats
    git checkout v5.2.1
  ```

### Step 3 : Compile, test and generate configuration files for Beats
Currently there are 5 Beats: filebeat, packetbeat, metricbeat,libbeat and heartbeat.

##### Step 3.1 : Do following changes to compile heartbeat

* Edit file `$GOPATH/src/github.com/elastic/beats/vendor/golang.org/x/net/ipv4/gen.go`

    ```diff
    @@ -58,7 +58,7 @@ func genzsys() error {
    switch {
    case runtime.GOOS == "dragonfly" || runtime.GOOS == "solaris":
           b = bytes.Replace(b, []byte("package ipv4\n"), []byte("// +build "+runtime.GOOS+"\n\npackage ipv4\n"), 1)
    -   case runtime.GOOS == "linux" && (runtime.GOARCH == "arm64" || runtime.GOARCH == "mips64" || runtime.GOARCH         == "mips64le" || runtime.GOARCH == "ppc64" || runtime.GOARCH == "ppc64le"):
    +   case runtime.GOOS == "linux" && (runtime.GOARCH == "arm64" || runtime.GOARCH == "mips64" || runtime.GOARCH == "mips64le" || runtime.GOARCH == "ppc64" || runtime.GOARCH == "ppc64le" || runtime.GOARCH == "s390x"):
                b = bytes.Replace(b, []byte("package ipv4\n"), []byte("//     +build "+runtime.GOOS+","+runtime.GOARCH+"\n\npackage ipv4\n"), 1)
            }
            b, err = format.Source(b)
    ```
	
* Edit file `$GOPATH/src/github.com/elastic/beats/vendor/golang.org/x/net/ipv6/gen.go`
	
	```diff
	@@ -58,7 +58,7 @@ func genzsys() error {
	switch {
    case runtime.GOOS == "dragonfly" || runtime.GOOS == "solaris":
           b = bytes.Replace(b, []byte("package ipv6\n"), []byte("// +build "+runtime.GOOS+"\n\npackage ipv6\n"), 1)
	-  case runtime.GOOS == "linux" && (runtime.GOARCH == "arm64" || runtime.GOARCH == "mips64" || runtime.GOARCH == "mips64le" || runtime.GOARCH == "ppc64" || runtime.GOARCH == "ppc64le"):
	+  case runtime.GOOS == "linux" && (runtime.GOARCH == "arm64" || runtime.GOARCH == "mips64" || runtime.GOARCH == "mips64le" || runtime.GOARCH == "ppc64" || runtime.GOARCH == "ppc64le" || runtime.GOARCH == "s390x"):
                b = bytes.Replace(b, []byte("package ipv6\n"), []byte("// +build "+runtime.GOOS+","+runtime.GOARCH+"\n\npackage ipv6\n"), 1)
        }
        b, err = format.Source(b)
	```

* Create a file having structure definition for sysICMPFilter  using below commands

    ```
    sudo cp $GOPATH/src/github.com/elastic/beats/vendor/golang.org/x/net/ipv6/zsys_linux_amd64.go $GOPATH/src/github.com/elastic/beats/vendor/golang.org/x/net/ipv6/zsys_linux_s390x.go 
    sudo cp $GOPATH/src/github.com/elastic/beats/vendor/golang.org/x/net/ipv4/zsys_linux_amd64.go $GOPATH/src/github.com/elastic/beats/vendor/golang.org/x/net/ipv4/zsys_linux_s390x.go 

    ```

To compile, test and generate configuration files for a particular Beat use the commands as shown below.

  ```
    cd $GOPATH/src/github.com/elastic/beats/<beat_name>
    make
    make unit-tests
    make system-tests
    make integration-tests
    make update (only for filebeat, packetbeat, metricbeat, heartbeat)
  ```
  _**Note:**_ libbeat is used as a base for developing customized Beats. Hence, ```make update``` cannot be executed for this beat.

For example, for Packetbeat:
   ```
   cd $GOPATH/src/github.com/elastic/beats/packetbeat
   make
   make unit-tests
   make system-tests
   make integration-tests
   make update
   ```

### Step 4 : To start individual Beats
To run a Beat use the command as shown below. 
  ```
  cd $GOPATH/src/github.com/elastic/beats/<beat_name>
  sudo ./<beat_name> -e -c <beat_name>.yml -d "publish" 
  ```
For example, for Packetbeat:
  ```
  cd $GOPATH/src/github.com/elastic/beats/packetbeat
  sudo ./packetbeat -e -c packetbeat.yml -d "publish"
  ```
  _**Note:**_ Above command cannot be used for libbeat.
  
###Reference:
https://github.com/elastic/beats/blob/v5.2.1/CONTRIBUTING.md