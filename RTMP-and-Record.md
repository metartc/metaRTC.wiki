# RTMP and Record 
需要X264或者X265，不能使用Openh264  
修改配置文件include/yang_config.h 设置Yang_Enable_Openh264为0  
修改配置文件yang_config.ini enc项 createMeta=1  
或者程序设置m_context->avinfo.enc.createMeta=1  