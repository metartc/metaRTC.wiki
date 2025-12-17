# Overview

The latest version of metaRTC, 7.0, improves support for Mac and iOS. iOS voice is implemented using audioUnit, while Mac voice is implemented using pure CoreAudio. New support for videoToolBox video encoding and decoding has been added.

# Library Compilation
## iOS Compilation

    sh cmake_lib_ios.sh
 
    #cmake_lib_ios.sh
    cd libmetartccore7
    ./cmake_ios64.sh
    cd ../libyangwhip7
    ./cmake_ios64.sh
    cd ../libmetartc7
    ./cmake_ios64.sh

## Mac Compilation
    #cmake arch
 
    SET(CMAKE_C_COMPILER /usr/bin/clang)
    SET(CMAKE_CXX_COMPILER /usr/bin/clang++)
 
    #Compiler settings
 
    set(CMAKE_C_STANDARD 11)
    set(CMAKE_C_STANDARD_REQUIRED ON)
    set(CMAKE_CXX_STANDARD 11)
    set(CMAKE_CXX_STANDARD_REQUIRED ON)
 
    #macOS/Xcode specific settings
    set(CMAKE_OSX_ARCHITECTURES "arm64")
    set(CMAKE_OSX_DEPLOYMENT_TARGET "11.0")
 
    if(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
        target_compile_options(mylib PRIVATE
           -Wdocumentation
            -Wdeprecated
        )
     
    endif()

## Demo Compilation

demo/metapushstream7 and demo/metaplayer7 already support Qt6.
Streaming demo metapushstream7

<img width="1833" height="1000" alt="image" src="https://github.com/user-attachments/assets/9ce6897a-9a35-4cbb-b925-b8211f85604d" />
Open the file CMakeLists.txt in Qt. On macOS, you need to use CMake to compile.

# MAC/iOS Video Encoding and Decoding
## Video Encoding
        if(videoInfo->videoEncHwType==0){//software encoding
     
    	    if (vcodec == Yang_VED_H264){
    #if Yang_Enable_Openh264
    	        return new YangOpenH264Encoder();
    #else
    	        return  new YangH264EncoderSoft();
    #endif
            }else if (vcodec == Yang_VED_H265){
    	        return new YangH265EncoderSoft();
           }
        }else{//hardware encoding
            //videoToolBox
            return new YangVideoEncoderMac();
     
        }
## Video Decoding
       if(videoInfo->videoDecHwType==0){//software decoding
    #if	Yang_Enable_H264Decoder
            return new YangH264DecoderSoft();
    #else
            return new YangVideoDecoderFfmpeg(videoInfo,vcodec);
    #endif
       }else{//hardware decoding
            return new YangVideoDecoderMac();
       }
