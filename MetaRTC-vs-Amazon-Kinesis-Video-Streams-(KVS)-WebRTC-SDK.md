# MetaRTC vs Amazon Kinesis Video Streams (KVS) WebRTC SDK  
### A Complete Comparison for Embedded Device Developers

Both **MetaRTC** and **Amazon Kinesis Video Streams WebRTC SDK (KVS-WebRTC)** are **pure C implementations** of WebRTC designed for embedded devices.  
However, their **goals, architecture, features, and performance characteristics** are fundamentally different.

This article provides a detailed, engineering-level comparison to help you choose the right solution for your product.

---

# 1. Product Positioning

## MetaRTC
MetaRTC is designed as a **standalone, full-stack WebRTC SDK** for embedded systems.  
It provides a complete implementation of WebRTC’s networking, security, and media stack, allowing devices to establish **direct peer-to-peer connections**, operate inside **local networks**, and integrate with **custom signaling systems**.

**Primary use cases:**

- IP cameras (multiple resolutions / streams)
- Robots and drones
- Industrial devices
- Low-latency audio/video communication
- Products requiring **independent WebRTC without cloud dependency**

---

## KVS-WebRTC (Amazon)
KVS-WebRTC is designed as a **cloud-integrated client SDK** that allows devices to stream audio/video **to AWS Kinesis Video Streams**.  
It implements only the subset of WebRTC required to connect a device to AWS’s signaling service and render the stream in a browser.

**Primary use cases:**

- Camera devices streaming to AWS  
- IoT devices needing cloud monitoring  
- Serverless cloud-managed video applications

> **Important:**  
> KVS-WebRTC **cannot operate independently**.  
> It requires AWS signaling and AWS STUN servers to function.

---

# 2. Architectural Differences

## MetaRTC Architecture
MetaRTC implements a *complete* WebRTC stack:

- ICE / ICE-Lite
- STUN and TURN (configurable)
- DTLS / SRTP
- Full RTP/RTCP support
- Adaptive bitrate & congestion control
- Flexible media pipelines
- P2P connection logic
- Customizable session/signaling logic
- UDP and optional TCP fallback
- Multi-stream, multi-track support

In short, MetaRTC provides **full control**, can run in **fully offline environments**, and is suitable for **large-scale product integration**.

---

## KVS-WebRTC Architecture
KVS-WebRTC provides only the components required for AWS cloud communication:

- AWS-managed signaling (mandatory)
- AWS STUN (mandatory)
- No TURN support
- Simplified ICE
- Basic DTLS/SRTP
- Single audio/video stream
- Media is routed **through AWS**, not P2P in most cases
- Designed mainly for “device → cloud → browser”

This architecture makes KVS-WebRTC suitable only for **cloud-streaming workflows**, not general WebRTC applications.

---

# 3. Feature Comparison

| Category | MetaRTC | KVS-WebRTC |
|---------|---------|------------|
| WebRTC stack completeness | Full implementation | Partial (simplified) |
| P2P support | ✔ Yes | ❌ No (AWS mandatory) |
| Offline / LAN support | ✔ Yes | ❌ No |
| Custom signaling | ✔ Fully supported | ❌ Not allowed |
| STUN/TURN | ✔ Custom STUN & TURN | ❌ AWS STUN only, no TURN |
| Multi-stream | ✔ Yes | ❌ Single stream |
| RTP/RTCP features | Full (NACK, PLI, FIR, extensions) | Simplified |
| Codecs | H.264, H.265, Opus, PCMA/PCMU | Primarily H.264 + Opus |
| Bitrate adaptation | Advanced | Limited |
| Platform support | Linux, RTOS, Android, iOS, Windows | Mainly Linux |
| Cloud dependency | None | Required |
| Customization | Very high | Very low |
| Production suitability | Independent products | AWS-managed devices |

**Summary:**  
MetaRTC is a true standalone WebRTC SDK.  
KVS-WebRTC is a cloud-dependent streaming tool.

---

# 4. Performance Comparison

## Latency
- **MetaRTC:** 50–200 ms end-to-end  
- **KVS-WebRTC:** 300–800 ms (because all signaling and often media flows through AWS)

## Resource Usage
- **MetaRTC:** optimized for embedded devices, low CPU/low RAM  
- **KVS-WebRTC:** heavier, not optimized for low-power SoCs

## Bandwidth Management
- **MetaRTC:** advanced adaptive bitrate, loss recovery, retransmission  
- **KVS-WebRTC:** minimal congestion control

## Scalability
- **MetaRTC:** supports multi-peer and multi-stream workflows  
- **KVS-WebRTC:** limited to AWS viewer count and single device stream

---

# 5. Summary

### MetaRTC
✔ Complete WebRTC implementation  
✔ Independent, customizable, offline-capable  
✔ Optimized for embedded/low-latency products  
✔ Suitable for mass-production hardware devices  

### KVS-WebRTC
✔ Good for “camera → AWS cloud → browser”  
✔ Deep AWS integration  
❌ Not suitable for P2P  
❌ Not suitable for offline/LAN products  
❌ Not extensible beyond AWS workflows  

---

# Final Conclusion

**In essence:**

> **MetaRTC = full WebRTC for real embedded products**  
> **KVS-WebRTC = AWS-connected camera streaming client**

---

