**Wireshark Network Traffic Analysis Report**
---------------------------------------------

**Tool Used:** Wireshark**Capture File:** youtube\_capture.pcap

### **Objective:**

To capture live network traffic using Wireshark, identify multiple network protocols during regular internet activity, and understand their roles in network communication.

### **Capture Summary:**

*   **Duration:** ~1 minute
    
*   **Interface Used:** Ethernet (Wired Network)
    
*   **Activity:** Accessed [https://www.youtube.com](https://www.youtube.com/) to generate live traffic
    

### **Identified Protocols:**

1.  **DNS (Domain Name System)**
    
    *   **Purpose:** Translates domain names (like youtube.com) to IP addresses
        
    *   **Details Observed:**
        
        *   Query Type: A and AAAA records
            
        *   Domain Queried: youtube.com, googlevideo.com, etc.
            
        *   Port: 53 (UDP)
            
2.  **TCP (Transmission Control Protocol)**
    
    *   **Purpose:** Reliable transport layer protocol, used to establish connections
        
    *   **Details Observed:**
        
        *   Three-way handshake (SYN, SYN-ACK, ACK)
            
        *   Port Numbers: 443 (HTTPS), 80 (HTTP), etc.
            
3.  **HTTP (HyperText Transfer Protocol)**
    
    *   **Purpose:** Transfer of web content (note: YouTube uses HTTPS, but some fallback HTTP may still appear)
        
    *   **Details Observed:**
        
        *   Method: GET or POST
            
        *   Host: Possibly 3rd-party content servers
            
        *   May redirect to HTTPS
            
4.  **TLS (Transport Layer Security)**
    
    *   **Purpose:** Encryption protocol for secure communication (used by HTTPS)
        
    *   **Details Observed:**
        
        *   Handshake packets: Client Hello, Server Hello
            
        *   Version: TLS 1.2 or 1.3
            
        *   Server Name Indication (SNI): youtube.com, googlevideo.com
            
5.  **QUIC/UDP (Optional - if seen)**
    
    *   **Purpose:** YouTube often uses **QUIC** (built on **UDP**) for faster streaming
        
    *   **Details Observed:**
        
        *   Protocol: UDP
            
        *   Port: 443
            
        *   Signatures of QUIC packets
            
6.  **Ethernet II (Data Link Layer)**
    
    *   **Purpose:** Defines how data is formatted for transmission at the data link layer
        
    *   **Details Observed:**
        
        *   Source and Destination MAC addresses
            
        *   Type: IPv4 or IPv6
            

### **Conclusion:**

The capture session while accessing **YouTube.com** on an Ethernet interface successfully revealed multiple key protocols involved in modern web browsing and streaming:

*   **DNS** and **TCP** as foundational components
    
*   **HTTP** and **TLS** for web and secure communications
    
*   **QUIC** or **UDP** likely used for high-speed video delivery
    
*   **Ethernet II** frames for link-layer transmission
    

This demonstrates an understanding of layered network communication and basic protocol analysis using Wireshark.