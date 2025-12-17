# metaRTC(ARM linux64) Compilation
If you only need the transport module, you only need openssl/srtp2/usrsctp.  
[Third-party library download](https://github.com/metartc/metaRTC/wiki/Third%E2%80%90party-library-download) 
# openssl
    export CC=/usr/bin/aarch64-linux-gnu-gcc
    ./Configure linux-aarch64
    make

# opus/libyuv/srtp

    create file cmake_arm.sh

    rm -rf build
    mkdir build
    cd build
    ARCH=aarch64.cmake
    cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=../$ARCH  ..
    make
 
    create file aarch64.cmake
    SET(CMAKE_SYSTEM_NAME Linux)
    SET(CMAKE_C_COMPILER aarch64-linux-gnu-gcc)
    SET(CMAKE_CXX_COMPILER aarch64-linux-gnu-g++)
     
    ./cmake_arm.sh

# libspeexdsp
    cd metaspeexdsp
    ./cmake_arm.sh



