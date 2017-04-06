# Building \<Package Name>   
Below versions of \<Package Name> are available in respective distributions at the time of this recipe creation:   
•	\<Distribution1> has \<default-version>  
•	\<Distribution2> has \<default-version>  
•	\<Distribution3> and \< Distribution4> have \<default-version>

The instructions provided below specify the steps to build \<Package Name> version \<version> on IBM z Systems for following distributions:
•	RHEL (6.8, 7.1, 7.2, 7.3)
•	SLES (11 SP4, 12, 12 SP1, 12 SP2)
•	Ubuntu (16.04, 16.10)

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing \<Package Name>  
#### 1.1) Install dependencies  

•	RHEL (6.8, 7.1):   
   	 ```
    	sudo < Dependencies >
    	```  

•	RHEL (7.1, 7.2, 7.3)  
  	 ```
     	sudo < Dependencies >
    	```  

•	SLES 11 SP4  
        ```
     	sudo < Dependencies >
     	```   

•	SLES (12, 12 SP1, 12 SP2)  
     	 ```
     	sudo < Dependencies >
     	```  

•	Ubuntu (16.04, 16.10)  
     	```
     	sudo < Dependencies >
     	```

#### 1.2) Download source code/tarball and blah blah blah…
```
      	Download Steps 1, Step 2 and so on
```
_**Note:** \<Your note>_  
#### 1.3) Build and Install \<Package Name>
```
      	Build Steps
```

#### 1.4) Modify below file for blah blah blah:
```diff
   @@ -12,7 +12,7 @@ source "${OS_ROOT}/contrib/node/install-sdn.sh"

-           Old line
+          New line
```

#### 1.5) Other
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
