# metaRTC7 mbedtls(PolarSSL) Compilation
mbed TLS (PolarSSL) is an implementation of the TLS and SSL protocols. Compared to OpenSSL, mbed TLS is more suitable for small embedded devices and has better performance. MetaRTC supports mbedTLS 2.0 and mbedTLS 3.0.
# mbedtls Compilation
Modify the parameters in mbedtls/mbedtls_config.h (mbedtls 3.0) and mbedtls/config.h (mbedtls 2.0) 

    removing the comment from #define MBEDTLS_SSL_DTLS_SRTP.
    mkdir build
    cd build
    cmake ..
    make
# srtp2 Compilation
Modify the CMakeLists.txt file to enable support for mbedtls, or add compilation parameters to enable mbedtls.
<img width="1642" height="335" alt="image" src="https://github.com/user-attachments/assets/fe3dcd17-008c-442c-ab20-b27c46fdc6ce" />

    mkdir build
    cd build
    cmake ..
    make
# metaRTC compilation
Modify parameters in yang_config.h

    0:mbedtls 1:openssl
    #define Yang_Enable_Openssl 1

