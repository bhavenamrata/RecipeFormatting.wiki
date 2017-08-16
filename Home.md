# Building TensorFlow

The instructions provided below specify the steps to build TensorFlow version 1.2.1 on Linux on IBM Z for 
Ubuntu 16.04/16.10/17.04.  


### _**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Building and Installing TensorFlow v1.2.1
 
#### 1.1) Install the dependencies

  * Ubuntu 16.04/16.10/17.04
  ```shell
  sudo apt-get update
  sudo apt-get install -y pkg-config zip g++ zlib1g-dev unzip git vim tar wget automake autoconf libtool make curl maven openjdk-8-jdk python-pip python-virtualenv python-numpy swig python-dev libcurl3-dev python-mock python-scipy bzip2 glibc* python-sklearn   
sudo easy_install pip
sudo pip install wheel backports.weakref portpicker

  ```

#### 1.2)  Build Bazel

* Download Bazel 
  ```shell
   cd /<source_root>/
   mkdir bazel && cd bazel
   wget https://github.com/bazelbuild/bazel/releases/download/0.4.5/bazel-0.4.5-dist.zip
   unzip bazel-0.4.5-dist.zip 
   chmod -R +w .
  ```

* Edit file   
  Make below changes in file `third_party/protobuf/3.0.0/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h`:    
  
  ```diff      
  +inline Atomic64 NoBarrier_AtomicIncrement(volatile Atomic64* ptr, 
  + Atomic64 increment) { 
  + return __atomic_add_fetch(ptr, increment, __ATOMIC_RELAXED); 
  +} 
  + 
  +inline void NoBarrier_Store(volatile Atomic64* ptr, Atomic64 value) { 
  + __atomic_store_n(ptr, value, __ATOMIC_RELAXED); 
  +} 
  + 
  +inline Atomic64 NoBarrier_AtomicExchange(volatile Atomic64* ptr, 
  + Atomic64 new_value) { 
  + return __atomic_exchange_n(ptr, new_value, __ATOMIC_RELAXED); 
  +} 
  + 
  +inline Atomic64 NoBarrier_Load(volatile const Atomic64* ptr) { 
  + return __atomic_load_n(ptr, __ATOMIC_RELAXED); 
  +}  
   #endif // defined(__LP64__)
   ```   


* Build Bazel

  ```shell
  bash ./compile.sh
  export PATH=$PATH:/<source_root>/bazel/output/
  ```  

  _**Note:** While building Bazel, if build fails with an error `java.lang.OutOfMemoryError: Java heap space `, add below java options in `scripts/bootstrap/compile.sh`:_  

  ```diff
  - run "${JAVAC}" -classpath "${classpath}" -sourcepath "${sourcepath}" \
  + run "${JAVAC}" -J-Xms1g -J-Xmx1g -classpath "${classpath}" -sourcepath "${sourcepath}" \
  ```  

#### 1.3)  Build TensorFlow

* Download TensorFlow
  ```shell
  cd /<source_root>/
  git clone https://github.com/tensorflow/tensorflow
  cd tensorflow
  git checkout v1.2.1
  ```

* Edit files   
    
  Apply below patch in file `/<source_root>/tensorflow/bazel-tensorflow/external/protobuf/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h`:    
  
  ```diff      
  @@ -128,6 +128,24 @@ inline Atomic64 NoBarrier_CompareAndSwap(volatile Atomic64* ptr, 
      return old_value; 
      } 
  +inline Atomic64 NoBarrier_AtomicIncrement(volatile Atomic64* ptr, 
  + Atomic64 increment) { 
  + return __atomic_add_fetch(ptr, increment, __ATOMIC_RELAXED); 
  +} 
  + 
  +inline void NoBarrier_Store(volatile Atomic64* ptr, Atomic64 value) { 
  + __atomic_store_n(ptr, value, __ATOMIC_RELAXED); 
  +} 
  + 
  +inline Atomic64 NoBarrier_AtomicExchange(volatile Atomic64* ptr, 
  + Atomic64 new_value) { 
  + return __atomic_exchange_n(ptr, new_value, __ATOMIC_RELAXED); 
  +} 
  + 
  +inline Atomic64 NoBarrier_Load(volatile const Atomic64* ptr) { 
  + return __atomic_load_n(ptr, __ATOMIC_RELAXED); 
  +}  
   #endif // defined(__LP64__)
   ```   

   Modify `/<source_root>/tensorflow/bazel-tensorflow/external/boringssl/src/include/openssl/base.h` as per below patch:  

  ```diff           
  + #elif defined(__s390x__)  
  + #define OPENSSL_64_BIT  
    #else  
    #error "Unknown target CPU"  
    #endif  
  ```    


* Configure (without GPU support)  

  ```shell
  ./configure
  Please specify the location of python. [Default is /usr/bin/python]:
  Found possible Python library paths:
    /usr/local/lib/python2.7/dist-packages
    /usr/lib/python2.7/dist-packages
  Please input the desired Python library path to use.  Default is [/usr/local/lib/python2.7/dist-packages]
   Using python library path: /usr/local/lib/python2.7/dist-packages
  Do you wish to build TensorFlow with MKL support? [y/N] N
   No MKL support will be enabled for TensorFlow
  Please specify optimization flags to use during compilation when bazel option "--config=opt" is specified [Default   is -march=native]:
  Do you wish to use jemalloc as the malloc implementation? [Y/n] Y
   jemalloc enabled
  Do you wish to build TensorFlow with Google Cloud Platform support? [y/N] N
   No Google Cloud Platform support will be enabled for TensorFlow
  Do you wish to build TensorFlow with Hadoop File System support? [y/N] N
   No Hadoop File System support will be enabled for TensorFlow
  Do you wish to build TensorFlow with the XLA just-in-time compiler (experimental)? [y/N] N
   No XLA JIT support will be enabled for TensorFlow
  Do you wish to build TensorFlow with VERBS support? [y/N] N
   No VERBS support will be enabled for TensorFlow
  Do you wish to build TensorFlow with OpenCL support? [y/N] N
   No OpenCL support will be enabled for TensorFlow
  Do you wish to build TensorFlow with CUDA support? [y/N] N
   No CUDA support will be enabled for TensorFlow
  Configuration finished
  ```  

* Build TensorFlow
  ```shell  
  bazel build -c opt //tensorflow/tools/pip_package:build_pip_package
   ```    

  _**Note:** If build fails with error: `Internal compiler killed/gcc crashed`, build using following command to restrict amount of memory used during build:  
`bazel build -c opt --local_resources 2048,.5,1.0  //tensorflow/tools/pip_package:build_pip_package`_  


#### 1.9)  Build TensorFlow wheel and Install TensorFlow

  ```shell
   cd /<source_root>/tensorflow
   bazel-bin/tensorflow/tools/pip_package/build_pip_package /tmp/tensorflow_wheel
   sudo pip install /tmp/tensorflow_wheel/tensorflow-1.2.1-cp27-cp27mu-linux_s390x.whl
  ```  

## Step 2: Verify TensorFlow (Optional)
* Run TensorFlow from command Line 

  ```shell
   $ python
    >>> import tensorflow as tf
    >>> hello = tf.constant('Hello, TensorFlow!')
    >>> sess = tf.Session()
    >>> print(sess.run(hello))
        Hello, TensorFlow!
    >>> a = tf.constant(10)
    >>> b = tf.constant(32)
    >>> print(sess.run(a + b))
       42
    >>>

  ```  


## References:
   https://www.tensorflow.org/  
   http://bazel.io/  
   https://github.com/tensorflow/tensorflow  