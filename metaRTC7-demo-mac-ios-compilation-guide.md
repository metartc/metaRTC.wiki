# summary


metaRTC7.0 began to fully support the mac/ios operating system, and the new version 7.0.023 mac os demo includes a push-pull demo of srs/zlm. The release version comes with the x64 version of the third-party library, and the arm version of the third-party library needs to be compiled by the developer.

# Source code download
Download file metartc7.023.7z  

https://github.com/metartc/metaRTC/releases/tag/7.0.023  
https://gitee.com/metartc/metaRTC/releases/tag/7.0.023  
![图片](https://github.com/metartc/metaRTC/assets/87118023/489bab63-1d54-4262-b991-cf913673d057)

# Compile and run QT project
qt open metaRTC project libmetartccore7/libmetartc7  
qt open demo project demo/metapushstream7 and demo/metaplayer7  
![图片](https://github.com/metartc/metaRTC/assets/87118023/98a84a08-29c4-4e92-8f44-287f7a70e020)

Click the right-click menu to build or rebuild and compile metartccore7 and metartc7  

![图片](https://github.com/metartc/metaRTC/assets/87118023/f8d1b5aa-1bc3-4410-965c-911ecdb8954e)

Enter the directory bin/app_debug after successful compilation  
![图片](https://github.com/metartc/metaRTC/assets/87118023/f8ff0b4c-000f-4eb9-b2d3-fbe3aed36675)

Click to display the package content, enter the Contents/MacOS directory, copy the yang_config.ini configuration file here, and the generated log file yang_log.log is also here.  
![图片](https://github.com/metartc/metaRTC/assets/87118023/7a667fc6-4c3c-4d2b-9698-e49bae0a5650)

Click the debug button in the lower left corner of QT to start the debug operation  
![图片](https://github.com/metartc/metaRTC/assets/87118023/5b07bdf5-6b5f-4c11-93e0-10b460a3c918)

# cmake compile
./cmake_lib_x64.sh




