
# Pure C Demo
    //p2p  

    typedef struct{
        void* context;
        void (*onIceStateChange)(void* context,int32_t uid,YangIceCandidateState iceState);
        void (*onConnectionStateChange)(void* context, int32_t uid,YangRtcConnectionState connectionState);
        void (*onIceCandidate)(void* context, int32_t uid,char* sdp);
        void (*onIceGatheringState)(void* context, int32_t uid,YangIceGatheringState gatherState);
    }YangIceCallback;
    conn->createDataChannel(&conn->peer);  
    if((err=conn->createOffer(&conn->peer, &localSdp))!=Yang_Ok){  
    	yang_error("createOffer fail",);  
    	goto cleanup;  
    }  
       
    if((err=conn->setLocalDescription(&conn->peer, localSdp))!=Yang_Ok){  
    		yang_error("setLocalDescription fail");  
    		goto cleanup;  
    }  
    //(*YangIceCallback)callback->onIceCandidate get candidate string
    


       
    ......  
    //get remote candidate 
    conn->addIceCandidate(&conn->peer,candidateStr);
    //get remote peer sdp  
    if((err=conn->setRemoteDescription(&conn->peer,remoteSdp))!=Yang_Ok){  
    	yang_error("setRemoteDescription fail!");  
    	goto cleanup;  
    }  