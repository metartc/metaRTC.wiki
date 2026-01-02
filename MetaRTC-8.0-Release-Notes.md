# Overview

We are thrilled to announce the launch of MetaRTC 8.0! As a high-performance, cross-platform real-time communication SDK based on the WebRTC standard, MetaRTC 8.0 achieves significant breakthroughs in architecture design, protocol support, and platform compatibility, providing developers with a more powerful and flexible real-time audio and video communication solution.
# 🚀 Key New Features
1. Completely Optimized New Architecture

    Modular Refactoring: Adopts a brand-new modular architecture design, decoupling functional components for easier customization and expansion.

    Performance Enhancement: Significantly optimizes communication latency, CPU and memory usage, and enhances processing capabilities in weak network conditions.

    Improved Maintainability: Clear code structure and standardized interfaces greatly reduce the barrier for secondary development.

    Plugin Support: Supports dynamic loading of audio and video processing plugins to flexibly meet specific scenario requirements.

2. Complete ICE Implementation

    FULL-ICE Support: Fully complies with RFC 8445 standard, supporting all ICE candidate types.

    LITE-ICE Mode: Introduces a lightweight ICE implementation, effectively reducing connection establishment time, especially suitable for resource-constrained environments.

    Intelligent Switching Mechanism: Automatically selects the optimal ICE strategy based on real-time network conditions.

    Enhanced NAT Traversal: Optimizes STUN/TURN interaction logic, significantly improving connection success rates in complex network environments.

3. Comprehensive RTOS Adaptation

    FreeRTOS Support: Fully adapted to FreeRTOS system, comprehensively supporting ARM Cortex-M/R/A series chips.

    RT-Thread Integration: Provides a one-stop RT-Thread software package for one-click integration.

    Zephyr OS Compatibility: Supports Zephyr RTOS, suitable for various IoT device development.

    Resource Optimization: Memory footprint can be as low as 200KB, perfectly suited for embedded devices.

    Real-time Guarantee: Optimizes task scheduling strategies for real-time operating systems to ensure timeliness of audio and video transmission.

4. AV1 Codec Support

    AV1 Encoder Integration: Integrates libaom encoder for efficient AV1 real-time encoding.

    Hardware Acceleration: Supports mainstream hardware encoding acceleration technologies such as Intel QSV and NVIDIA NVENC.

    Adaptive Bitrate: Employs intelligent bitrate control algorithms to dynamically adjust AV1 encoding parameters based on network conditions.

    SVC Support: Supports AV1 Scalable Video Coding (SVC) to enhance network adaptability.

    Performance Optimization: Specifically optimizes encoding latency to meet high real-time communication requirements.

5. WebRTC TCP Transport Support

    TCP Channel Establishment: Fully implements the WebRTC over TCP protocol stack.

    Firewall Penetration: Significantly enhances connection capabilities in enterprise firewall environments.

    TLS Encryption: Supports DTLS over TCP to ensure end-to-end transmission security.

    Congestion Control: Adopts dedicated congestion control algorithms tailored for TCP characteristics.

    Fallback Mechanism: Supports intelligent UDP/TCP switching to comprehensively improve connection reliability.

# 📋 Platform Compatibility
Supported Operating Systems

    Desktop Systems: Windows 7+, macOS 10.12+, Linux (Ubuntu 16.04+, CentOS 7+)

    Mobile Platforms: Android 5.0+, iOS 10.0+

    Embedded Systems: FreeRTOS, RT-Thread, Zephyr, VxWorks

    Browsers: Chrome 60+, Firefox 55+, Safari 11+, Edge 79+

Hardware Architectures

    x86/x64

    ARM (Cortex-M/R/A series)

    MIPS

    RISC-V

    LoongArch

# 🔧 Development Features
API Improvements

    Unified Interface: Provides completely consistent cross-platform APIs, significantly reducing platform adaptation efforts.

    Simplified Configuration: Streamlines the initialization configuration process, with default parameters suitable for most application scenarios.

    State Management: Enhanced state machine and error handling mechanisms improve system robustness.

Development Tools

    Enhanced Sample Code: Provides 20+ complete examples covering various typical application scenarios.

    Debugging Tools: Built-in network diagnostic and stream analysis tools to aid development and debugging.

    Comprehensive Documentation: API documentation coverage exceeds 95%, accompanied by detailed developer guides.

# 🎯 Application Scenarios
1. AI Large Model Terminal Devices

    Smart Robots: Enables real-time video interaction, remote precise control, and efficient multi-robot collaboration.

    IoT Devices: Supports audio and video transmission for low-power IoT devices, suitable for scenarios like smart home monitoring.

    Embedded AI Devices: Provides real-time video analysis and feedback capabilities for edge computing devices.

2. In-Vehicle Intelligent Systems

    Smart Cockpit: Supports in-vehicle multi-screen interaction,车载 video conferencing, and remote expert assistance.

    Remote Autonomous Driving: Provides real-time high-definition video transmission, remote driving control, and low-latency monitoring capabilities.

    V2X Vehicle Networking: Enables inter-vehicle video communication and real-time road condition sharing.

3. Smart Wearables and Companion Devices

    AI Smart Glasses: Supports first-person perspective live streaming, remote expert guidance, and AR video overlay.

    Smart Companion Devices: Suitable for heartwarming scenarios like remote companionship for the elderly and children, and home security monitoring.

    Smart Watches/Bracelets: Empowers miniature wearable devices with voice and video communication capabilities.

    Children's Smart Cameras: Provides safety monitoring, parent-child interaction, and automatic encrypted content transmission.

4. Traditional Application Scenarios

    Video Conferencing Systems: Supports enterprise-level large-scale concurrent video conferences.

    Online Education: Enables real-time interactive classrooms and low-latency screen sharing.

    Gaming Social: Supports in-game voice chat and video live streaming.

    Security Monitoring: Provides real-time video surveillance and remote inspection capabilities.

    Telemedicine: Supports medical imaging transmission and remote consultations.

# 🔄 Migration Guide
Upgrading from MetaRTC 7.x

    API Changes: Some APIs have been refactored; please refer to the official migration documentation.

    Configuration Updates: Initialization configuration parameters have been adjusted; please update accordingly.

    Dependency Libraries: Update third-party libraries to the specified versions to ensure compatibility.

    Build System: The CMake configuration has been comprehensively updated; it is recommended to regenerate the project.

Backward Compatibility

    Maintains compatibility with the main APIs of MetaRTC 7.x.

    Provides a smooth transition compatibility layer to reduce upgrade costs.

    Supports automatic conversion of old version configuration files.

# 🔍 In-depth Technical Highlights
Optimizations for New Scenarios

    AI Terminal Optimization:

        Achieves collaborative optimization of AI inference and video encoding.

        Supports efficient model deployment on edge computing devices.

        Extremely low resource consumption enables basic real-time communication capabilities even on 32-bit MCUs.

    In-Vehicle System Features:

        Optimizes 5G/4G network fast switching mechanisms.

        Ensures connection stability during vehicle movement.

        Supports synchronous multi-camera capture and processing.

    Wearable Device Adaptation:

        Provides ultra-low power standby mode.

        Supports fusion of miniature sensor data with video streams.

        Enhances privacy protection and end-to-end encrypted transmission.

Thank you to all users for your continued support of the MetaRTC project! We firmly believe that MetaRTC 8.0 will deliver an exceptional real-time communication experience. Especially in emerging fields such as AIoT, smart vehicles, and smart wearables, MetaRTC 8.0 aspires to be the powerful technological foundation for your innovative applications.

Making real-time communication ubiquitous.

Sincerely,
The MetaRTC Development Team
