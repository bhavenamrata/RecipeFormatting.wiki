# Building HAWQ   

The instructions provided below specify the steps to build HAWQ on IBM z Systems for following distributions:
•	RHEL 7.1

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing HAWQ  
#### 1.1) Install dependencies  

•	RHEL7.1 :   

    sudo yum install -y man passwd tar which git mlocate links make bzip2 net-tools autoconf automake libtool \ 
        m4 gcc gcc-c++ gdb bison flex gperf maven indent libuuid-devel krb5-devel expat-devel libxml2-devel \ 
        perl-ExtUtils-Embed pam-devel python-devel snappy-devel libyaml-devel libevent-devel bzip2-devel \ 
        openssl-devel openldap-devel readline-devel net-snmp-devel apr-devel libesmtp-devel cmake \ 
        libstdc++.so.6 openssh-clients openssh-server perl-JSON perl-Env libboost* glibc libcurl-devel \ 
        snappy.s390x json-c-devel.s390x boost* wget curl unzip zlib zlib-devel java-1.8.0-openjdk-devel \ 
        pkgconfig  postgresql.s390x postgresql-devel.s390  

    sudo yum -y groupinstall "Development Tools"   


#### 1.2) Edit file `/etc/sysctl.conf` to include below contents and execute `sysctl -p` after modifying the file:

```
      	kernel.shmmax = 1000000000
	kernel.shmmni = 4096
	kernel.shmall = 4000000000
	kernel.sem = 250 512000 100 2048
	kernel.sysrq = 1
	kernel.core_uses_pid = 1
	kernel.msgmnb = 65536
	kernel.msgmax = 65536
	kernel.msgmni = 2048
	net.ipv4.tcp_syncookies = 0
	net.ipv4.conf.default.accept_source_route = 0
	net.ipv4.tcp_tw_recycle = 1
	net.ipv4.tcp_max_syn_backlog = 200000
	net.ipv4.conf.all.arp_filter = 1
	net.ipv4.ip_local_port_range = 1281 65535
	net.core.netdev_max_backlog = 200000
	vm.overcommit_memory = 2
	fs.nr_open = 3000000
	kernel.threads-max = 798720
	kernel.pid_max = 798720
	# increase network
	net.core.rmem_max=2097152
	net.core.wmem_max=2097152
```

#### 1.3) Edit file `/etc/security/limits.conf` to include below contents:

```
      	soft nofile 2900000
	hard nofile 2900000
	soft nproc 131072
	hard nproc 131072
```  

#### 1.4) Build and Install Protobuf referring the [link](https://github.com/linux-on-ibm-z/docs/wiki/Building-Google-Protobuf-2.5.0), begin from section 'Building Google Protobuf 2.5.0'
	







_**Note:** \<Your note>_  
#### 1.4) Build and Install \<Package Name>
```
      	Build Steps
```

#### 1.5) Modify below file for blah blah blah:
```diff
   @@ -12,7 +12,7 @@ source "${OS_ROOT}/contrib/node/install-sdn.sh"

-           Old line
+          New line
```

#### 1.6) Other
```
	Step 1, Step 2 and so on ….
```

## Step 2: Testing (Optional)
#### 2.1)  Any other prerequisite for testing
```
Step no 1,2, 3 and so on…
```
#### 2.2) Run all test cases
```
Test Steps
```
_**Note:** In case test case “abc” fails, modify below file:_ OR  
_**Note:** There are few test cases failures related to “def” which are also observed on Intel x86 and can be ignored._ OR  
_**Note:** Any note_  

#### Step 3: Other

## References:
