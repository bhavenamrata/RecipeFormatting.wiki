# Building TensorFlow

The instructions provided below specify the steps to build TensorFlow version 1.4.1 on Linux on IBM Z for the following distributions:  

* Ubuntu (16.04, 17.10)


### _**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Building and Installing TensorFlow v1.4.1
 
#### 1.1) Install the dependencies

  * Ubuntu 16.04
 ```shell
  sudo apt-get update  
  sudo apt-get install -y pkg-config zip g++ zlib1g-dev unzip git vim tar wget automake autoconf libtool make curl maven openjdk-8-jdk python-pip python-virtualenv python-numpy swig python-dev libcurl3-dev python-mock python-scipy bzip2 glibc* python-sklearn   
  sudo easy_install pip  
  sudo pip install wheel backports.weakref portpicker futures grpc enum34  
 ```

 * Ubuntu 17.10
 ```shell
  sudo apt-get update  
  sudo apt-get install -y pkg-config zip g++ zlib1g-dev unzip git vim tar wget automake autoconf libtool make curl maven openjdk-8-jdk python-pip python-virtualenv python-numpy swig python-dev libcurl3-dev python-mock python-scipy bzip2 glibc*  
  sudo easy_install pip  
  sudo pip install wheel backports.weakref portpicker futures grpc scikit-learn enum34   
 ```

#### 1.2)  Build Bazel

* Download Bazel 
  ```shell
   cd /<source_root>/
   mkdir bazel && cd bazel
   wget https://github.com/bazelbuild/bazel/releases/download/0.7.0/bazel-0.7.0-dist.zip
   unzip bazel-0.7.0-dist.zip 
   chmod -R +w .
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

##### 1.3.1)  Build without vectorization   
* Download source code
  ```shell
  cd /<source_root>/
  git clone https://github.com/linux-on-ibm-z/tensorflow
  cd tensorflow
  git checkout v1.4.1-s390x
  ```  

* Configure (without GPU support)  

  ```shell
  ./configure  
  You have bazel 0.7.0- (@non-git) installed.  
  Please specify the location of python. [Default is /usr/bin/python]:  
  Found possible Python library paths:  
    /usr/lib/python2.7/dist-packages  
    /usr/local/lib/python2.7/dist-packages  
  Please input the desired Python library path to use.  Default is [/usr/lib/python2.7/dist-packages]  
  /usr/local/lib/python2.7/dist-packages  
  Do you wish to build TensorFlow with jemalloc as malloc support? [Y/n]: Y  
  jemalloc as malloc support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with Google Cloud Platform support? [Y/n]: N  
  No Google Cloud Platform support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with Hadoop File System support? [Y/n]: N  
  No Hadoop File System support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with Amazon S3 File System support? [Y/n]: N  
  No Amazon S3 File System support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with XLA JIT support? [y/N]: N  
  No XLA JIT support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with GDR support? [y/N]: N  
  No GDR support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with VERBS support? [y/N]: N  
  No VERBS support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with OpenCL support? [y/N]: N  
  No OpenCL support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with CUDA support? [y/N]: N  
  No CUDA support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with MPI support? [y/N]: N  
  No MPI support will be enabled for TensorFlow.  

  Please specify optimization flags to use during compilation when bazel option "--config=opt" is specified [Default is -march=native]:  
  Add "--config=mkl" to your bazel command to build with MKL support.  
  Please note that MKL on MacOS or windows is still not supported.  
  If you would like to use a local MKL instead of downloading, please set the environment variable "TF_MKL_ROOT" every time before build.  
  Configuration finished  
  ```  

* Modify `tensorflow/workspace.bzl` to change `nsync` code version to be downloaded  
  ```diff  
  diff --git a/tensorflow/workspace.bzl b/tensorflow/workspace.bzl  
  index 53a75fd..8f5e7ce 100644  
  --- a/tensorflow/workspace.bzl  
  +++ b/tensorflow/workspace.bzl  
  @@ -426,11 +426,12 @@ def tf_workspace(path_prefix="", tf_repo_name=""):  
   native.http_archive(  
       name = "nsync",  
       urls = [  
  -          "http://mirror.bazel.build/github.com/google/nsync/archive/ad722c76c6e6653f66be2e1f69521b7f7517da55.tar.gz",  
  +          "http://mirror.bazel.build/github.com/google/nsync/archive/4fc8ff3e7626c5f24bc9674438d8257f0ffc226c.tar.gz",  
             # "https://github.com/google/nsync/archive/ad722c76c6e6653f66be2e1f69521b7f7517da55.tar.gz",  
         ],  
  -      sha256 = "7dd8ca49319f77e8226cd020a9210a525f88ac26e7041c59c95418223a1cdf55",  
  -      strip_prefix = "nsync-ad722c76c6e6653f66be2e1f69521b7f7517da55",  
  +      sha256 = "ffbbe828f3d0bef75462e34801de5cea31d10aa63eaa42a4ed74c46521bdfd58",  
  +      strip_prefix = "nsync-4fc8ff3e7626c5f24bc9674438d8257f0ffc226c",  
     )  
  ```  

* Build TensorFlow
  ```shell  
  bazel build --config opt //tensorflow/tools/pip_package:build_pip_package
   ```    


##### 1.3.2)  Build with vectorization on z13 and higher (Optional)   

* On Ubuntu 16.04 only, build and install gcc 6.3.0
  ```shell
  cd /<source_root>/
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

  ```
  make  
  sudo make install  
  export PATH=/opt/gcc/bin:$PATH  
  
  sudo ln -sf /opt/gcc/bin/gcc /usr/bin/gcc
  export C_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/6.3.0/include  
  export CPLUS_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/6.3.0/include  
  sudo ln -sf /opt/gcc/lib64/libstdc++.so.6 /usr/lib/s390x-linux-gnu/libstdc++.so.6  
  ```  


* Download source code
  ```shell
  cd /<source_root>/
  git clone https://github.com/linux-on-ibm-z/tensorflow
  cd tensorflow
  git checkout v1.4.1-s390x-opt
  ```  

* Configure (without GPU support)  

  ```shell
  ./configure  
  You have bazel 0.7.0- (@non-git) installed.  
  Please specify the location of python. [Default is /usr/bin/python]:  
  Found possible Python library paths:  
    /usr/lib/python2.7/dist-packages  
    /usr/local/lib/python2.7/dist-packages  
  Please input the desired Python library path to use.  Default is [/usr/lib/python2.7/dist-packages]  
  /usr/local/lib/python2.7/dist-packages  
  Do you wish to build TensorFlow with jemalloc as malloc support? [Y/n]: Y  
  jemalloc as malloc support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with Google Cloud Platform support? [Y/n]: N  
  No Google Cloud Platform support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with Hadoop File System support? [Y/n]: N  
  No Hadoop File System support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with Amazon S3 File System support? [Y/n]: N  
  No Amazon S3 File System support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with XLA JIT support? [y/N]: N  
  No XLA JIT support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with GDR support? [y/N]: N  
  No GDR support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with VERBS support? [y/N]: N  
  No VERBS support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with OpenCL support? [y/N]: N  
  No OpenCL support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with CUDA support? [y/N]: N  
  No CUDA support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with MPI support? [y/N]: N  
  No MPI support will be enabled for TensorFlow.  

  Please specify optimization flags to use during compilation when bazel option "--config=opt" is specified [Default is -march=native]:  
  Add "--config=mkl" to your bazel command to build with MKL support.  
  Please note that MKL on MacOS or windows is still not supported.  
  If you would like to use a local MKL instead of downloading, please set the environment variable "TF_MKL_ROOT" every time before build.  
  Configuration finished  
  ```  

* Build TensorFlow
  ```shell  
  bazel build -c opt --config=opt  --copt="-mzvector" //tensorflow/tools/pip_package:build_pip_package
   ```    


#### 1.4)  Build TensorFlow wheel and install TensorFlow  

  ```shell
   cd /<source_root>/tensorflow
   bazel-bin/tensorflow/tools/pip_package/build_pip_package /tmp/tensorflow_wheel
   sudo pip install /tmp/tensorflow_wheel/tensorflow-1.2.1-cp27-cp27mu-linux_s390x.whl
  ```  

## Step 2: Verify TensorFlow (Optional)  
* Run TensorFlow from command Line   

  ```shell
   $ cd /<source_root>/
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

## Step 3: Execute Test Suite (Optional)  

* Modify `/<source_root>/tensorflow/bazel-tensorflow/external/boringssl/src/include/openssl/base.h` as per below patch:  

  ```diff           
  --- bazel-tensorflow/external/boringssl/src/include/openssl/base.h     
  +++ bazel-tensorflow/external/boringssl/src/include/openssl/base.h_new  
  @@ -94,6 +94,8 @@
   #elif defined(__pnacl__)
   #define OPENSSL_32_BIT
   #define OPENSSL_PNACL
  +#elif defined(__s390x__)
  +#define OPENSSL_64_BIT
   #else
   #error "Unknown target CPU"
   #endif
  ```    

* Modify `/<source_root>/tensorflow/bazel-tensorflow/external/farmhash_archive/src/farmhash.h` as per below patch:  

  ```diff  
  --- bazel-tensorflow/external/farmhash_archive/src/farmhash.h_new     
  +++ bazel-tensorflow/external/farmhash_archive/src/farmhash.h   
  @@ -292,4 +292,37 @@
  
  }  // namespace NAMESPACE_FOR_HASH_FUNCTIONS

  +/* gently define FARMHASH_BIG_ENDIAN when detected big-endian machine */
  +#if defined(__BIG_ENDIAN__)
  +  #if !defined(FARMHASH_BIG_ENDIAN)
  +    #define FARMHASH_BIG_ENDIAN
  +  #endif
  +#elif defined(__LITTLE_ENDIAN__)
  +  // nothing for little-endian
  +#elif defined(__BYTE_ORDER__) && defined(__ORDER_LITTLE_ENDIAN__) && (__BYTE_ORDER == __ORDER_LITTLE_ENDIAN__)
  +  // nothing for little-endian
  +#elif defined(__BYTE_ORDER__) && defined(__ORDER_BIG_ENDIAN__) && (__BYTE_ORDER == __ORDER_BIG_ENDIAN__)
  +  #if !defined(FARMHASH_BIG_ENDIAN)
  +    #define FARMHASH_BIG_ENDIAN
  +  #endif
  +#elif defined(__linux__) || defined(__CYGWIN__) || defined( __GNUC__ ) || defined( __GNU_LIBRARY__ )
  +  #include <endian.h> // libc6-dev, GLIBC
  +  #if BYTE_ORDER == BIG_ENDIAN
  +    #if !defined(FARMHASH_BIG_ENDIAN)
  +      #define FARMHASH_BIG_ENDIAN
  +    #endif
  +  #endif
  +#elif defined(__OpenBSD__) || defined(__NetBSD__) || defined(__FreeBSD__) || defined(__DragonFly__) || defined(__s390x__)
  +  #include <sys/endian.h>
  +  #if BYTE_ORDER == BIG_ENDIAN
  +    #if !defined(FARMHASH_BIG_ENDIAN)
  +      #define FARMHASH_BIG_ENDIAN
  +    #endif
  +  #endif
  +#elif defined(_WIN32)
  +  // Windows is (currently) little-endian
  +#else
  +  #error "Unable to determine endianness!"
  +#endif /* __BIG_ENDIAN__ */
  +
   #endif  // FARM_HASH_H_
  ```

* Run complete testsuite  

  ```shell
  bazel --host_jvm_args="-Xms512m" --host_jvm_args="-Xmx1024m" test --test_timeout 300,450,1200,3600 --build_tests_only -- //tensorflow/... -//tensorflow/compiler/...   

  ```
* Run individual test 
  ```shell
  bazel test  -c opt //tensorflow/<module_name>:<testcase_name>
  ```  
    For example,   
    ```shell
    bazel test  -c opt //tensorflow/python/kernel_tests:topk_op_test
    ```  
 
    _**Note:**  Below test is failing in v1.2.1 however it has been removed on master:_  
   `//tensorflow/python/tools:saved_model_cli_test`  
     
    _**Note:**  Below tests fail on s390x as they import saved data which was generated for Little Endian. Hence these failures can be ignored:_   
   `//tensorflow/c:c_api_test`  
   `//tensorflow/cc/saved_model:loader_test`   
   `//tensorflow/contrib/session_bundle:bundle_shim_py_test`  
   `//tensorflow/contrib/session_bundle:bundle_shim_test`  
   `//tensorflow/contrib/session_bundle:session_bundle_py_test`  
   `//tensorflow/contrib/session_bundle:session_bundle_test`  
   `//tensorflow/go:test`  
   `//tensorflow/java:SavedModelBundleTest`    
   `//tensorflow/python/feature_column:feature_column_test`  
   `//tensorflow/tools/tfprof/internal:tfprof_show_test`  
   `//tensorflow/tools/tfprof/internal:tfprof_stats_test`  
   `//tensorflow/tools/tfprof/internal:tfprof_tensor_test`    

    _**Note:**  Below tests are failing on s390x and investigation is in progress:_   
   `//tensorflow/contrib/image:image_ops_test`  
   `//tensorflow/core/kernels:spectrogram_test`  
   `//tensorflow/core/util/tensor_bundle:tensor_bundle_test`  
   `//tensorflow/core:lib_io_snappy_snappy_buffers_test`  
   `//tensorflow/core:lib_io_table_test`  


## References:
   https://www.tensorflow.org/  
   http://bazel.io/  
   https://github.com/tensorflow/tensorflow   