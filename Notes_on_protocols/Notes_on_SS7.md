# Notes on SS7

References:
 - https://web.archive.org/web/20150722061655/http://www.informit.com/library/library.aspx?b=Signaling_System_No_7
 - https://www.itu.int/ITU-T/recommendations/rec.aspx?rec=15042
 - https://youtu.be/wVyu7NB7W6Y?si=5FH_9yJM19gp0DIK
 - https://www.patton.com/whitepapers/intro-to-ss7-tutorial/
 - https://people.cs.rutgers.edu/~rmartin/teaching/fall04/cs552/readings/ss7.pdf

Signalling system No. 7 (SS7) is a stack of signalling protocols, which was initially developed by ITU (CCITT) in the 1980s. Since then, SS7 standards have become a
generic stack which is widely applied in public switched telephone networks (PSTNs) all over the world. With the growth of mobile telecommunications and the appearance
of the mobile application part (MAP) and Camel application part (CAP) protocols, SS7 stack became suitable for public land mobile networks (PLMNs), e.g., 2G, 3G networks.
Later, SS7 migrated to the signalling transport or SIGTRAN stack developed by the Internet Engineering Task Force (IETF) which allows operators to set
up interconnection of SS7-based networks over Internet protocol (IP) networks. Furthermore, the SS7 logic migrated to Diameter signalling protocol which is
currently widely used for interconnection of IP multimedia subsystem (IMS)-based networks, including 4G (VoLTE/ViLTE).

At the development stage, SS7 was designed to be managed by operators with the understanding that anyone connected to the SS7 network was considered trustworthy. 
With the current network environment, including interconnection over the Internet, SS7-based networks have become vulnerable and can be easily attacked. Moreover,
the latest move to Diameter protocol has not solved any of the basic vulnerabilities found in SS7.

Presently, there have been multiple cases where SS7 vulnerabilities have been used for different hackers' attacks. Amongst well-known attacks on SS7 networks 
include telephone spam, spoofing numbers, location tracking, subscriber fraud, intercept calls and messages, denial of service (DoS), infiltration attacks,
routing attacks, etc.

The goal of Recommendation ITU-T Q.3062 is to define the signalling requirements for authentication of signalling messages, in order for operators to be able 
to verify the authenticity of signalling exchanges based on an accepted trust anchor. This Recommendation includes codes and signalling procedures based on Recommendation ITU-T Q.3057.

Other references:
 - https://www.mcmsnj.net/cms/lib07/nj01911694/centricity/domain/134/ss7_protocol_overview.pdf
 - https://www.patton.com/whitepapers/intro_to_ss7_tutorial.pdf
 - https://www.synway.net/Download/Brochure/SS7_Datasheet.pdf
 - https://www.etsi.org/deliver/etsi_i_ets/300300_300399/30037401/01_60/ets_30037401e01p.pdf
 - https://www.etsi.org/deliver/etsi_en/301100_301199/30114005/01.01.01_20/en_30114005v010101c.pdf
 - https://www.dialogic.com/~/media/manuals/docs/globalcall_for_ss7_v1.pdf


## Introduction

 - reference: http://www.informit.com/library/content.aspx?b=Signaling_System_No_7&seqNum=8

SS7/C7 is a signaling network and protocol that is used worldwide to bring telecommunications networks, both fixed-line and cellular, to life. Setting up phone calls, providing cellular roaming and messaging, and converged voice/data services, such as Internet Call Waiting, are only a few of the vast number of ways that SS7/C7 is used in the communications network. SS7/C7 is at the very heart of telecommunications, and as voice networks and data networks converge, SS7/C7 will provide the technology to bridge the gap between the two worlds. Anyone who is interested in telecommunications should have a solid understanding of SS7/C7. The convergence of voice and data has extended the need to understand this technology into the realm of those working with data networks.

## The evolution of signaling

 - reference: http://www.informit.com/library/content.aspx?b=Signaling_System_No_7&seqNum=9

This chapter is intended to provide a sound introduction to the world of telecommunications signaling. It is particularly written for those readers who have little or no signaling knowledge. It provides a solid foundation to help you grasp signaling ideas, concepts, terminology, and methods. A strong foundation will provide the novice reader with a better understanding of the book's main topic: Signaling System No. 7. Today, Signaling System No. 7 is the most advanced and widely used signaling system for both cellular and fixed-line telecommunications networks.

This chapter covers the following topics:

What signaling is and why it is relevant
 - Overview of subscriber and network signaling
 - The history of signaling and the development of the Public Switched Telephone Network (PSTN)
 - Overview of the Channel Associated Signaling (CAS) method of signaling and its common implementations
 - Overview of the Common Channel Signaling (CCS) method of signaling and its operational modes
 - The limitations of CAS and CCS


Signaling System No. 7, known more commonly in North America as SS7 and elsewhere as C7, is both a network architecture and a series of protocols that provide telecommunications signaling. In order to begin studying SS7, you must first learn what telecommunications signaling is by studying its origins and purpose.

The ITU-T defines signaling as, [47] "The exchange of information (other than by speech) specifically concerned with the establishment, release and other control of calls, and network management, in automatic telecommunications operation."

In telecommunications, the network's components must indicate (that is, signal) certain information to each other to coordinate themselves for providing services. As such, the signaling network can be considered the telecommunications network's nervous system. It breathes life into the infrastructure. Richard Manterfield, author of Telecommunications Signaling, has stated this poetically [103]:

> "Without signaling, networks would be inert and passive aggregates of components. Signaling is the bond that provides dynamism and animation, transforming inert components into a living,
> cohesive and powerful medium."

For example, if a subscriber wishes to place a call, the call must be signaled to the subscriber's local switch. The initial signal in this process is the off-hook condition the subscriber causes by lifting the handset. The action of lifting the handset signals to the network that the subscriber wishes to engage telephony services. The local switch should then acknowledge the request for telephony services by sending back a dial tone, which informs the subscriber that he can proceed to dial the called party number. The subscriber has a certain amount of time to respond to the dial tone by using the telephone keypad to signal the digits that comprise the called party number. The network signals that it is receiving the dialed digits with silence (as opposed to a dial tone).

Up to this point, the signaling is known as subscriber signaling and takes place between the subscriber and the local switch. Subscriber signaling is also known as access signaling. The "Subscriber Signaling" section of this chapter further describes subscriber signaling.

#### NOTE

The calling party is often referred to as the A party. Similarly, the called party is referred to as the B party.

When a complete called party number is received or enough digits are collected to allow the routing process to proceed, the calling party's local switch begins signaling to the other nodes that form part of the core network.

The signaling that takes place between core network nodes (and switches and, over the past two decades, databases) is known as network signaling.


#### NOTE

Switches are also known as exchanges; within the United States, the term exchange is used interchangeably with Central Office (CO) or End Office (EO).

Network signaling is also known as inter-switch signaling, network-network signaling, or trunk signaling.

The purpose of network signaling is to set up a circuit between the calling and called parties so that user traffic (voice, fax, and analog dial-up modem, for example) can be transported bi-directionally. When a circuit is reserved between both parties, the destination local switch places a ringing signal to alert the called party about the incoming call. This signal is classified as subscriber signaling because it travels between a switch (the called party's local switch) and a subscriber (the called party). A ringing indication tone is sent to the calling party telephone to signal that the telephone is ringing. If the called party wishes to engage the call, the subscriber lifts the handset into the off-hook condition. This moves the call from the set-up phase to the call phase.

At some point in the call phase, one of the parties will wish to terminate the call, thereby ending the call phase. The calling party typically initiates this final phase, which is known as the clear-down or release phase. The subscriber signals the network of the wish to terminate a call by placing the telephone back in the on-hook condition; hence, subscriber signaling. The local switch proceeds with network signaling to clear the call down. This places an expensive resource (the circuit) back to an idle condition, where it can be reserved for another call.

The previous high-level example relates to a basic telephone service call; that is, simple call setup and clear down. As you will discover, the signaling network can do far more than carry the digits you dial, release calls, notify the network that you went on or off-hook, and so forth. The signaling network can also translate toll-free numbers into "routable" numbers, validate credit and calling cards, provide billing information, remove faulty trunks from service, provide the support for supplementary services (such as caller ID), allow you to roam with your cellular telephone, and makes local number portability (LNP) possible. This list is by no means exhaustive; see Chapters 3, "The Role of SS7," and 11, "Intelligent Networks (IN)," for more example services.

The main function of signaling is still that of circuit supervision: setting up and clearing down circuits (that is, trunks). Traditionally, once a circuit was set up, no other signaling was performed apart from releasing the call; therefore, all calls were simple, basic telephone service calls. However, modern telephone networks can perform signaling while a call is in progress, especially for supplementary services—for example, to introduce another called party into the call, or to signal the arrival of another incoming call (call waiting) to one of the parties. In fact, since the 1980s, signaling can take place even when there is not a call in place. This is known as non-circuit related signaling and is simply used to transfer data between networks nodes. It is primarily used for query and response with telecommunications databases to support cellular networks, intelligent networks, and supplementary services. For example, in Public Land Mobile Networks (PLMNs), the visitor location register (VLR) that is in charge of the area into which the subscriber has roamed updates the home location register (HLR) of the subscriber's location. PLMNs make much use of non-circuit-related signaling, particularly to keep track of roaming subscribers. Chapter 13, "GSM and ANSI-41 Mobile Application Part (MAP)," covers this topic in more detail.

Network signaling is further described in the "Network Signaling" section of this chapter.

### The history of signaling 

To appreciate signaling in today's network and its role in future networks, let's examine the history of signaling. The history of signaling has been inextricably linked to the history of telecommunications and, in particular, switching. As telecommunications advances, so do the signaling systems that support it.

#### 1889–1976

The earliest telephone switches were manual; operators used a switchboard and wire cords to connect and disconnect all calls. The first manual exchange occurred in 1878 in New Haven, Connecticut. It was introduced to avoid the imminent problem of running wires from each telephone to every other telephone (a fully meshed topology). The first manual switch appeared in Great Britain in 1879. It was also within this same year that subscribers came to be called by numbers rather than by names. Within a decade of introducing the manual switch, the United States had 140,000 subscribers and a staggering 8000 exchanges—that is, a switch for every 17.5 subscribers!

A subscriber who was connected to a manual switch would crank a lever to electronically send an alerting signal that lit up a bulb on the operator's switchboard. The operator would then connect her telephone to the calling line, and ask for the called number. Next the operator would connect her telephone to the called line, where she would place a ringing signal. If the called party answered the call, the operator would establish the connection by plugging in a cord between the two terminal jacks on the switchboard. 

Signaling, as we know it today, began around 1889 with the invention of the Strowger exchange (which was patented 1891). The Strowger exchange was an electromechanical device that provided automatic switching using the simple idea of two-motion selectors for establishing calls between two subscribers. It was also known as a step-by-step switch because it followed pre-wired switching stages from start to finish.

#### Inveting  the Strowger Exchange

Almon B. Strowger was a schoolteacher and part-time undertaker. His reportedly constant feuds with manual switchboard operators inspired him to develop an automatic switching system and the dial telephone so he could bypass manual switchboard operators [102]. One reported feud concerned an alleged business loss resulting from the complete lack of privacy offered by a manual exchange. Strowger claimed that an operator at the new manual exchange in Connecticut had intentionally directed a call to a competitor—an allegation that gave rise to tales that the operator was either married to or was the daughter of a competing undertaker. Strowger moved from Topeka to Kansas City, where he hoped his new, larger funeral home would earn him his fortune. However, he suffered a similar fate there; he believed that the manual operators there were intentionally giving his customers a busy signal. Strowger therefore decided to do away with operators; he hired several electromechanical technicians, who created the first automatic exchange within a year. As a result, the telephone became faster, easier to use, and more private for everyone.

The first Strowger exchange in the United States opened in La Porte, Indiana in 1892 and had the switching capacity for ninety-nine lines. Lobby groups protested at the automatic exchange, and one lobby group championed the personalized service afforded by manual exchanges. The lobby group did not have much success, however; manual switchboards could not service the dramatic increase in telephone subscribers. By 1900 there were 1.4 million telephones in the United States.

In Great Britain, the first Strowger exchange opened at Epsom in Surrey in 1912. The last Strowger switch was not removed from the British Telecom (BT) service network until June 23, 1995, when it was removed from Crawford, Scotland.

Strowger sold his patents to his associates for $1,800 in 1896 and sold his share in the company for $10,000 in 1898. He died in 1902. In 1916, his patents were sold to Bell Systems for $2.5 million dollars.

Strowgers' dial telephone is considered the precursor of today's touch-tone phone. It had three buttons: one for hundreds, one for tens, and one for units. To call the number 322, the caller had to push the hundreds button three times, the tens button two times, and the units button two times.

In 1896 the Automatic Electric Company developed a rotary dial to generate the pulses. This method of transmitting the dialed digits became known as pulse dialing and was commonplace until the latter half of the twentieth century, when tone dialing became available. See "Address Signals" in the "Subscriber Signaling" section of this chapter for a discussion of pulse and touch-tone dialing. It is interesting to note that early users did not like the dial pulse handset because they felt they were doing the "telephone company's job."

Even in Great Britain in 1930, the majority of all local and long distance calls were still connected manually through an operator. But gradually, calls placed between subscribers served by the same local switch could be dialed without the help of an operator. Therefore, only subscriber signaling was required because an operator would perform any inter-switch signaling manually. In the decades that followed, it became possible to dial calls between subscribers who were served by nearby switches. Thus the requirement for network signaling was born. Most large U.S. cities had automatic exchanges by 1940.

Direct Distance Dialing (DDD) was introduced in the United States in the 1950s. DDD allowed national long distance calls to be placed without operator assistance, meaning that any switch in the United States could route signaling to any other switch in the country. International Direct Distance Dialing (IDDD) became possible in the 1960s, thus creating the requirement for signaling between international switches.

From 1889 to 1976, signaling had three main characteristics, which resulted because only basic telephone services were available [102]:
 - Signaling was fairly simple. All that was required of the signaling system was the setting-up and releasing of circuits between two subscribers.
 - Signaling was always circuit-related; that is, all signals related directly to the setting-up or clearing of circuits.
 - There was a deterministic relationship, known as Channel Associated Signaling (CAS), between the signaling and the voice traffic it controlled. The "Channel Associated Signaling" section of this chapter discusses CAS.

### 1976 to Present Day
Another form of signaling was introduced in 1976: Common Channel Signaling (CCS). The "Common Channel Signaling" section of this chapter further explains CSS.

CCS has been used to implement applications beyond the scope of basic telephone service, including Intelligent Networks (INs), supplementary services, and signaling in cellular mobile networks. As you will learn, SS7 is the modern day CCS system that is used for network signaling. As with any technical subject, signaling can be split into a number of classifications. The broadest classification is whether the signaling is subscriber or networked signaling. The following sections discuss these types of signaling.



**SS7 (Signaling System No. 7)** is a **telecommunications signaling protocol** used primarily in **Public Switched Telephone Networks (PSTNs)** and **mobile networks** (like GSM, 3G, and 4G) to manage call setup, routing, and other network functions. It was developed in the **1970s** by the **International Telecommunication Union (ITU)** and remains a foundational technology for global telephony.

---

### **Key Features of SS7**
1. **Purpose**:
   - Enables **real-time signaling** between network elements (e.g., switches, gateways, databases).
   - Manages **call routing, authentication, billing, and mobility** (e.g., handovers in mobile networks).
   - Supports **short message service (SMS)** and other supplementary services.

2. **Architecture**:
   SS7 operates over a **separate signaling network** (not the same as the voice/data path) and consists of:
   - **Message Transfer Part (MTP)**: Handles routing and delivery of signaling messages.
     - **MTP Level 1**: Physical layer (e.g., E1/T1 links).
     - **MTP Level 2**: Link-level protocols (error correction, flow control).
     - **MTP Level 3**: Network-level routing (message forwarding).
   - **Application-Layer Protocols**:
     - **ISUP (ISDN User Part)**: For circuit-switched call setup/teardown.
     - **TCAP (Transaction Capabilities Application Part)**: For database queries (e.g., HLR, VLR in mobile networks).
     - **SCCP (Signaling Connection Control Part)**: Manages connections between applications.
     - **CAP (CAMEL Application Part)**: For mobile roaming and prepaid services.

3. **Components**:
   - **SS7 Nodes**:
     - **Signal Transfer Points (STPs)**: Relay signaling messages (like routers).
     - **Service Control Points (SCPs)**: Databases (e.g., HLR in mobile networks) storing subscriber info.
     - **Service Switching Points (SSPs)**: Network switches (e.g., mobile base stations) that route calls/signals.
     - **Signal Transfer Access Points (STAPs)**: Interface between SS7 and other networks (e.g., IP-based).

4. **Use Cases**:
   - **Mobile Networks**: Handles **call routing, authentication, and mobility** (e.g., GSM’s HLR/VLR interactions).
   - **VoIP/Telephony**: Used in **PSTN interconnections** and **VoIP gateways**.
   - **SMS**: Transports SMS messages between networks.
   - **Emergency Services**: Enables **E911/112** routing.
   - **Fraud Prevention**: Supports **number portability** and **authentication**.

---

### **How SS7 Works (Simplified)**
1. **Call Setup Example**:
   - When you dial a number, your **SSP** (e.g., mobile tower) sends a **ISUP/IAM (Initial Address Message)** to the destination network’s SSP via SS7.
   - The **STP** relays the message to the destination SSP.
   - The destination SSP checks the **HLR (Home Location Register)** via **TCAP** to verify the subscriber’s location.
   - If valid, the call is connected; otherwise, it’s rejected (e.g., "Number not in service").

2. **SMS Flow**:
   - An SMS from your phone is sent to the **SMSC (Short Message Service Center)**, which uses SS7 to route the message to the recipient’s network.

---

### **Security Concerns (SS7 Vulnerabilities)**
SS7 was designed for **reliability**, not security, making it susceptible to attacks:
- **SS7 Spoofing**: Attackers can **impersonate STPs/SCPs** to intercept calls/SMS (e.g., **IMSI catchers**).
- **Location Tracking**: Hackers can **query HLRs** to track mobile users’ locations.
- **Call Interception**: **Man-in-the-middle (MITM)** attacks to eavesdrop on calls/SMS.
- **Denial-of-Service (DoS)**: Overloading STPs with fake messages to disrupt services.
- **Number Porting Exploits**: Tricking SS7 into transferring a number to a malicious carrier.

**Notable Incidents**:
- **2014**: Researchers demonstrated **SS7-based SMS interception** (e.g., reading WhatsApp messages via SMS).
- **2017**: **FBI used SS7** to track a suspect’s iPhone location (controversial due to lack of transparency).
- **2020s**: **Mobile carriers** (e.g., AT&T, Vodafone) have started **securing SS7** with encryption (e.g., **Diameter Protocol** for 4G/5G).

---

### **SS7 vs. Modern Alternatives**
| Feature          | SS7                          | Diameter (4G/5G)               | SIP (VoIP)               |
|------------------|------------------------------|--------------------------------|--------------------------|
| **Protocol**     | Circuit-switched             | Packet-switched (IP-based)     | IP-based (VoIP)          |
| **Use Case**     | PSTN, GSM, 3G                | LTE/5G, VoLTE, IMS            | VoIP, SIP trunking       |
| **Security**     | Weak (plaintext)             | Stronger (TLS, IKEv2)          | Depends on implementation |
| **Speed**        | ~100ms latency               | ~50ms (optimized)              | ~100ms (VoIP)            |
| **Mobility**     | Supports HLR/VLR              | Uses **HSS (Home Subscriber Server)** | Stateless (SIP registrars) |

---
### **Is SS7 Still Used?**
- **Yes**, but **phasing out** in favor of:
  - **Diameter Protocol** (for 4G/5G, VoLTE, IMS).
  - **SIP (Session Initiation Protocol)** for VoIP.
  - **5G’s Network Functions Virtualization (NFV)** (e.g., cloud-based HSS).
- **Mobile networks** still rely on SS7 for **roaming and legacy interoperability**, but **encryption is being added** (e.g., **Diameter over TLS**).

---
### **How to Protect Against SS7 Attacks?**
1. **Carriers**:
   - Deploy **Diameter/IMS** for 4G/5G.
   - Use **SS7 firewalls** (e.g., **Nokia, Ericsson, Radcom**).
   - Encrypt SS7 traffic (e.g., **IPsec, TLS**).
2. **Users**:
   - Use **end-to-end encrypted apps** (WhatsApp, Signal, Telegram) instead of SMS.
   - Enable **two-factor authentication (2FA)** to mitigate SIM-swap attacks.
3. **Regulations**:
   - **GDPR/Privacy Laws**: Limit SS7-based location tracking.
   - **FCC/ITU**: Push for **SS7 security standards**.

---
### **Fun Fact**
SS7 was designed in the **1970s** when **cybersecurity was not a priority**—today, it’s a **target for state-sponsored hacking** (e.g., **NSA, Russian hackers**).

---
### **Further Reading**
- [ITU-T SS7 Standards](https://www.itu.int/en/ITU-T/ss7/Pages/default.aspx) (Official docs)
- [SS7.org](http://www.ss7.org/) (Community resources)
- [NIST SS7 Security Guide](https://csrc.nist.gov/projects/ss7-security)


The **physical medium** for **SS7 (Signaling System No. 7)** depends on the **network infrastructure** and era of deployment. SS7 was designed to work over **dedicated, high-reliability circuits** optimized for signaling rather than voice/data traffic. Here’s a breakdown of the physical media used:

---

### **1. Traditional SS7 Physical Media (Legacy Networks)**
#### **A. Leased Circuit Lines (Primary Rate & Basic Rate)**
SS7 primarily uses **synchronous digital hierarchy (SDH)** or **synchronous optical networking (SONET)** circuits, but historically relied on:
- **E1 (European Standard)**
  - **2.048 Mbps** (30 B+D channels: 32 channels total).
  - Each **B-channel (64 kbps)** can carry SS7 signaling.
  - **Frame structure**: 256 bits (24 B-channels + 8 bits for framing/alignment).
  - Used in **Europe, Africa, Asia, and some parts of the Americas**.

- **T1 (North American Standard)**
  - **1.544 Mbps** (24 B-channels + 1 framing bit).
  - Each B-channel is **64 kbps**, but SS7 signaling is multiplexed over multiple channels.
  - Less common for SS7 today (more for voice/data).

- **E3/T3 (Higher Capacity)**
  - **E3**: 34 Mbps (16 E1s bundled).
  - **T3**: 44.736 Mbps (28 T1s bundled).
  - Used for **high-capacity SS7 links** between major nodes (e.g., STPs).

#### **B. Fiber Optic Cables (Modern SS7)**
- SS7 **must** run over **fiber optics** in modern networks because:
  - E1/T1 copper lines are **limited in distance** (~2 km for T1, ~5 km for E1 without repeaters).
  - Fiber provides **long-distance, high-speed, and reliable** transmission.
- **SDH/SONET** (Synchronous Digital Hierarchy) frames SS7 traffic over fiber:
  - **SDH**: Used in Europe/Asia (STM-1: 155.52 Mbps, STM-4: 622 Mbps).
  - **SONET**: Used in North America (OC-3: 155.52 Mb7bps, OC-12: 622 Mbps).

#### **C. Wireless Backhaul (Rare for SS7)**
- SS7 **rarely** uses wireless (e.g., microwave, satellite) because:
  - Signaling must be **low-latency and reliable**.
  - Wireless links introduce **jitter and packet loss**, which SS7 (a circuit-switched protocol) cannot tolerate well.
- **Exception**: Some **remote SSPs** (e.g., rural towers) may use wireless backhaul to connect to the SS7 network.

---

### **2. How SS7 Traffic is Carried Over the Physical Medium**
SS7 messages are **not sent raw** over E1/T1/fiber. Instead:
1. **Multiplexing**:
   - SS7 signaling is **time-division multiplexed (TDM)** into the B-channels of E1/T1.
   - Each SS7 message is **fragmented** into smaller **Message Transfer Part (MTP) packets** (Level 2/3).
   - These packets are then **interleaved** with voice/data traffic in the TDM frame.

2. **SDH/SONET Framing**:
   - In modern networks, SS7 is carried over **SDH/SONET containers** (e.g., **VC-3 for E1, VC-4 for E3**).
   - The **MTP Level 1** (physical layer) ensures error-free delivery over fiber.

3. **Link & Network Layer**:
   - **MTP Level 2**: Handles **error detection/correction** (e.g., CRC checks).
   - **MTP Level 3**: Routes SS7 messages between **Signal Transfer Points (STPs)**.

---
### **3. Visual Example: E1 Frame Structure for SS7**
| Bit Position | Function                          | SS7 Relevance                          |
|--------------|-----------------------------------|----------------------------------------|
| 0            | Framing bit (F)                   | Synchronization                         |
| 1-8          | Channel 0 (unused in SS7)         | -                                      |
| 9-16         | Channel 1 (B-channel)             | **SS7 signaling** (if assigned)        |
| ...          | ...                               | ...                                    |
| 193-256      | Channel 31 (D-channel)            | **Signaling Link (SL) for MTP Level 2**|

- The **D-channel (bits 193-256)** carries **MTP Level 2 signaling** (link management).
- **B-channels (e.g., Channel 16)** may carry **SS7 user messages** (e.g., ISUP, TCAP).

---
### **4. Why Not IP? (SS7 vs. IP Networks)**
SS7 was designed **before IP existed** and has **fundamental differences**:
| Feature          | SS7                          | IP (e.g., Diameter, SIP)               |
|------------------|------------------------------|----------------------------------------|
| **Transport**    | E1/T1/SDH/SONET (TDM)        | Ethernet/IP (Packet-switched)          |
| **Latency**      | ~10-50 ms                    | ~50-100 ms (IP overhead)               |
| **Reliability**  | Built-in error correction     | Depends on TCP/UDP (vulnerable to loss)|
| **Scalability**  | Fixed circuit capacity       | Flexible (MPLS, SDN)                   |
| **Security**     | No encryption by default      | Can use TLS/IPSec                       |

---
### **5. Modern SS7: IP-Based Alternatives**
While SS7 still uses **physical media like fiber/E1**, newer protocols are replacing it:
- **Diameter Protocol** (for 4G/5G):
  - Runs over **IP/Ethernet** (UDP, often encrypted with TLS).
  - Used in **LTE’s HSS, VoLTE, and IMS**.
- **SIP (Session Initiation Protocol)**:
  - Used in **VoIP** (e.g., Skype, WebRTC).
  - Runs over **IP networks** (no TDM).
- **5G’s NFV/SDN**:
  - SS7 is being **virtualized** (e.g., **vSS7**) but still relies on **underlying fiber/E1**.

---
### **6. Key Takeaways**
1. **Primary Physical Media**:
   - **E1 (2.048 Mbps)** – Most common in non-North American networks.
   - **T1 (1.544 Mbps)** – Historically used in the U.S.
   - **Fiber Optic (SDH/SONET)** – Always used for long-distance SS7.
   - **E3/T3** – For high-capacity intercontinental links.

2. **Not Over Wi-Fi or Cellular**:
   - SS7 **cannot** run over **4G/5G radio links** (too unreliable for signaling).
   - It requires **dedicated backhaul** (fiber/E1).

3. **Legacy but Still Critical**:
   - SS7 is **not going away soon** due to **roaming agreements** and **PSTN interoperability**.
   - However, **encryption (e.g., Diameter over TLS) is being added** to secure it.

---
### **7. Example SS7 Network Topology**
```
[Mobile User]
       ↓
[BTS (Base Station)] → (Wireless) → [BSC] → (E1/Fiber) → [MSC/SGP] ←→ [SS7 Network]
       ↑
[SS7 Network] → [STP (Signal Transfer Point)] → [SCP (HLR/VLR)] → [Destination MSC]
```
- The **E1/fiber link** carries SS7 signaling between the **MSC (SSP)** and **STP/SCP**.
- If the destination is abroad, SS7 messages traverse **international fiber cables**.

---
### **8. Tools to Inspect SS7 Over Physical Media**
If you’re analyzing SS7 traffic, you might use:
- **Protocol Analyzers**:
  - **Tecore TAPS** (SS7-specific).
  - **Wireshark** (with SS7 dissectors).
- **Hardware**:
  - **SS7 Tap** (passive monitoring device).
  - **E1/T1 Analyzers** (e.g., **JDSU, Spirent**).

---
### **9. Future of SS7’s Physical Medium**
- **Short-term**: SS7 will **coexist with Diameter/IMS** for years due to **legacy roaming**.
- **Long-term**:
  - **Fiber dominance** will continue (SS7 over SDH/SONET).
  - **Encryption** (e.g., **Diameter over TLS**) will replace plaintext SS7.
  - **5G’s cloud-native SS7** (vSS7) may reduce reliance on E1/T1.

---
### **Summary Table**
| **Aspect**               | **Physical Medium**                          | **Protocol Layer**               |
|--------------------------|---------------------------------------------|----------------------------------|
| **Legacy SS7**           | E1 (2.048 Mbps), T1 (1.544 Mbps)            | MTP Level 1 (TDM)                |
| **Modern SS7**           | Fiber (SDH/SONET), E3/T3                    | MTP Level 2/3 (Error-corrected)  |
| **Alternative (4G/5G)**  | IP/Ethernet (Gigabit/LAN)                   | Diameter, SIP (Packet-switched)   |


In **SS7 (Signaling System No. 7)**, the network is composed of **specialized nodes** that handle signaling, routing, and database queries. These nodes work together to enable **call setup, routing, mobility management, and supplementary services** in telephony and mobile networks. Below is a breakdown of the **key SS7 nodes** and their roles:

---

### **1. Signal Transfer Point (STP)**
**Role**:
- Acts as a **relay node** for SS7 messages (similar to a router in IP networks).
- **Routes signaling messages** between **Service Switching Points (SSPs)** and **Service Control Points (SCPs)**.
- Provides **message queuing and retransmission** in case of link failures.
- Often deployed in **redundant pairs** for high availability.

**Key Functions**:
- **Message forwarding** (MTP Level 3 routing).
- **Link management** (MTP Level 2 error recovery).
- **Traffic aggregation** (reduces SSP-SCP direct connections).

**Example**:
If a call from New York needs to reach London, the STP in the U.S. forwards the SS7 message to an STP in Europe before it reaches the destination SSP.

---

### **2. Service Switching Point (SSP)**
**Role**:
- The **primary network element** that **originates, terminates, or switches calls**.
- Acts as a **gateway** between the **user plane (voice/data)** and the **control plane (SS7 signaling)**.
- Found in:
  - **Mobile networks**: **Mobile Switching Center (MSC)** or **Base Station Controller (BSC)**.
  - **Landline networks**: **Local Exchange (LE)** or **Tandem Switch**.

**Key Functions**:
- **Call setup/teardown** (using ISUP for circuit-switched calls).
- **Querying databases** (e.g., HLR for mobile subscriber info via TCAP).
- **Interfacing with users** (e.g., dialing a number triggers SS7 signaling).

**Example**:
When you dial a number, your **SSP (MSC)** sends an **Initial Address Message (IAM)** via SS7 to route the call.

---

### **3. Service Control Point (SCP)**
**Role**:
- A **database node** that stores **subscriber and service-related information**.
- Responds to queries from **SSPs** (e.g., "Is this number valid?" or "Where is this mobile user?").
- Does **not** handle call routing directly—it provides **data** to SSPs/STPs.

**Types of SCPs**:
| **SCP Type**       | **Database**               | **Function**                                  |
|--------------------|----------------------------|-----------------------------------------------|
| **Home Location Register (HLR)** | Mobile subscriber data | Stores **IMSI, MSISDN, location, roaming info**. |
| **Authentication Center (AUC)** | Authentication keys | Handles **SIM card authentication**.          |
| **Equipment Identity Register (EIR)** | IMEI database | Blocks **stolen/blacklisted devices**.        |
| **Visitor Location Register (VLR)** | Temporary data | Caches subscriber info for faster access.     |
| **Short Message Service Center (SMSC)** | SMS queue | Stores SMS messages for delivery.            |
| **Prepaid Database** | Call credit balance | Manages **prepaid calling limits**.           |

**Example**:
When a mobile user roams, the **VLR** (temporary SCP) queries the **HLR** (permanent SCP) via SS7 to get the subscriber’s location.

---

### **4. Signal Transfer Access Point (STAP)**
**Role**:
- A **hybrid node** that acts as an **interface between SS7 and non-SS7 networks**.
- Used when **SS7 needs to connect to IP-based networks** (e.g., VoIP, Diameter).
- Often found in **gateways** (e.g., PSTN ↔ VoIP).

**Example**:
A **VoIP gateway** might use a STAP to translate **SS7 signaling (ISUP)** into **SIP** for VoIP calls.

---

### **5. Other SS7-Related Nodes**
| **Node**               | **Role**                                                                 | **Example**                          |
|------------------------|--------------------------------------------------------------------------|--------------------------------------|
| **Media Gateway (MGW)** | Converts between **circuit-switched (SS7) and packet-switched (VoIP)**. | PSTN ↔ SIP trunking.                 |
| **Signaling Gateway**  | Translates between **SS7 and Diameter/SIP**.                            | 3GPP ↔ IMS (VoLTE).                  |
| **SS7 Firewall**       | Monitors/blocks malicious SS7 traffic (e.g., spoofing).                 | Radcom, Nokia SS7 Firewall.          |
| **SS7 Tap**            | Passive monitoring device to **capture SS7 messages** for analysis.      | Tecore TAPS.                         |

---

### **6. SS7 Network Topology Example**
Here’s how these nodes interact in a **mobile call scenario**:
```
[Mobile User] → [BTS] → [BSC] → [MSC (SSP)]
       ↓ (SS7 Signaling)
[STP] → [HLR (SCP)] → [VLR (SCP)] → [STP] → [Destination MSC (SSP)]
       ↓ (Voice Path)
[PSTN/VoIP Gateway] → [Destination User]
```

1. **SSP (MSC)** sends a query to the **HLR (SCP)** via **STP** to check the subscriber’s location.
2. **STP** relays the message to the **VLR (SCP)** for temporary data.
3. The **destination MSC (SSP)** sets up the call path.
4. **STAP** (if present) may translate SS7 into SIP for VoIP.

---

### **7. SS7 Nodes in 4G/5G (Evolution)**
While SS7 is being replaced by **Diameter/IMS** in modern networks, its nodes are evolving:
| **SS7 Node**       | **4G/5G Equivalent**               | **Protocol**       |
|--------------------|------------------------------------|--------------------|
| STP                | **Diameter Agent** (or **SS7 Proxy**) | Diameter, SIP      |
| SSP                | **MSC Server / PSTN Gateway**      | Diameter, SIP      |
| SCP (HLR)          | **Home Subscriber Server (HSS)**   | Diameter           |
| VLR                | **MME (Mobility Management Entity)** | Diameter           |
| SMSC               | **SMF (Session Management Function)** | HTTP/REST (5G)    |

---

### **8. Key Takeaways**
| **Node**          | **Primary Role**                          | **Key Protocols Used**       |
|-------------------|-------------------------------------------|------------------------------|
| **STP**           | Relay SS7 messages (like a router).      | MTP Level 3                  |
| **SSP**           | Originate/terminate calls (MSC, LE).     | ISUP, TCAP                   |
| **SCP**           | Database for subscriber/service data.     | TCAP, CAP (for mobile)       |
| **STAP**          | Bridge SS7 ↔ IP (VoIP, Diameter).        | SIP, Diameter                 |
| **HLR/VLR**       | Mobile subscriber location/auth data.     | TCAP                         |

---
### **9. Visual Diagram of SS7 Nodes**
```
[User Device]
       ↓
[SSP (MSC/LE)] → (SS7) → [STP] → [SCP (HLR)] ←→ [STP] → [SSP (Destination)]
       ↑
[STAP] (if VoIP gateway is involved)
```

---
### **10. Common SS7 Attacks Targeting These Nodes**
| **Attack**               | **Affected Node** | **Impact**                          |
|--------------------------|-------------------|-------------------------------------|
| **SS7 Spoofing**         | STP, SSP          | Fake routing (call interception).   |
| **HLR Query Flooding**   | SCP (HLR)         | DoS on subscriber databases.        |
| **IMSI Catchers**        | SSP, STP          | Location tracking via SS7 queries.  |
| **Number Porting Fraud** | SCP (HLR)         | Redirecting numbers to malicious carriers. |
| **SMS Interception**     | SMSC              | Reading SMS via SS7.               |

---
### **11. Tools to Monitor SS7 Nodes**
- **Protocol Analyzers**:
  - **Tecore TAPS** (SS7-specific).
  - **Wireshark** (with SS7 plugins).
- **SS7 Firewalls**:
  - **Radcom SS7 Firewall**.
  - **Nokia SS7 Security Manager**.
- **Simulators**:
  - **SS7Soft** (for testing).
  - **OpenSS7** (open-source SS7 stack).

---
### **12. Future of SS7 Nodes**
- **Short-term**: SS7 will remain for **roaming and legacy PSTN** until **2030+**.
- **Long-term**:
  - **Diameter/IMS** will replace SS7 in **4G/5G core networks**.
  - **5G’s cloud-native SS7** (e.g., **vSS7**) may reduce hardware dependency.
  - **Encryption** (e.g., **Diameter over TLS**) will secure SS7-like functions.

---
### **Summary Table**
| **Node**       | **Function**                          | **Where It’s Used**               | **Key Protocol**       |
|----------------|---------------------------------------|-----------------------------------|------------------------|
| **STP**        | Relay SS7 messages.                   | Global SS7 network.               | MTP Level 3            |
| **SSP**        | Switch calls (MSC, LE).               | Mobile/PSTN networks.             | ISUP, TCAP             |
| **SCP**        | Database for subscriber data.         | HLR, VLR, SMSC.                   | TCAP                   |
| **STAP**       | Bridge SS7 ↔ IP (VoIP).               | PSTN ↔ VoIP gateways.             | SIP, Diameter           |
| **HLR**        | Stores mobile subscriber info.         | GSM/3G networks.                  | TCAP                   |
| **VLR**        | Caches subscriber data temporarily.    | Roaming scenarios.                | TCAP                   |

---
### **Final Answer**
SS7 networks consist of **five primary node types**:
1. **STP** (Signal Transfer Point) – Relays messages.
2. **SSP** (Service Switching Point) – Handles calls (MSC, LE).
3. **SCP** (Service Control Point) – Databases (HLR, VLR, SMSC).
4. **STAP** (Signal Transfer Access Point) – Bridges SS7 ↔ IP.
5. **Secondary Nodes** (MGW, Firewalls, Taps) – Support functions.

Each node plays a critical role in **call routing, authentication, and mobility**, but **security remains a major challenge** due to SS7’s lack of built-in encryption. Modern networks are gradually replacing SS7 with **Diameter/IMS**, though full migration will take years.








