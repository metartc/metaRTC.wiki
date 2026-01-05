# Pure C P2P
    static void yang_onIceCandidate(void* context, int32_t uid,char* cadidateStr){
      //get local cadidateStr
    }
    
    YangPeerConnection8 *peer;
    peer->peer.peerCallback.iceCallback.onIceCandidate=yang_onIceCandidate;
    
    ......
    
    //get remote candidateStr
    peer->addIceCandidate(&peer->peer,candidateStr);
# C++ P2P
    class YangRtcDemo:public YangCallbackIce......{
    public:
    	......
    	void onIceCandidate(int32_t  uid,char* sdp);
        .......
    }
    
    void YangRtcDemo::onIceCandidate(int32_t  uid,char* candidateStr){
    	//get the candidate and send it to the remote peer
    }
    ......
    
    //get remote candidateStr
    peer->addIceCandidate(candidateStr);
# Push stream format 
    //YangFrame payload data nb: data length
    //frametype: YANG_Frametype_I (I-frame) YANG_Frametype_P (P-frame or B-frame)
    //I-frame (00,00,00,01)+sps+(00,00,00,01)+pps+(00,00,00,01)+I-frame e.g., 
    00,00,00,01,67,42,c0,1f,8c,8d,40,50,1e,d0,0f,08,84,6a,00,00,00,01,68,ce,3c,80,00,00,00,01,65,b8,00,04,00,00,13,88,c5
    
    //P-frame or B-frame For example: 00,00,00,01,61,e0,00,40,00,be,41,38,22,93,df
    
    //Remove start code 00,00,00,01, and get 61,e0,00,40,00,be,41,38,22,93,df