 - https://wtl.be/
 - https://antenasgsm.com/
 - https://www.nperf.com/en/map/ES/-/-/signal
 - https://chipdiplo.ceias.eu/industry-ecosystem
 - https://www.xataka.com/servicios/mi-vecino-tiene-datos-yo-no-que-caida-telecomunicaciones-fue-desigual-durante-apagon-espana
 - https://www.xataka.com/basics/omv-que-que-se-diferencia-operadores-tradicionales
 - https://madridsecreto.co/cobertura-falla-apagon-madrid/
 - https://www.20minutos.es/tecnologia/actualidad/apagon-corte-luz-espana-por-que-falla-cobertura-movil-5704679/
 - https://www.20minutos.es/tecnologia/actualidad/apagon-espana-2025-red-movil-operadoras-vodafone-telefonica-masorange-operadoras-5704831/
 - https://maldita.es/malditatecnologia/20250429/telecomunicaciones-internet-cobertura-movil-apagon/
 - https://www.adslzone.net/noticias/operadores/apagon-operadoras-esperando-volver/
 - https://theobjective.com/economia/telecomunicaciones/2025-04-28/solo-algunas-personas-tienen-internet/
 - https://gigs.com/blog
 - https://gigs.com/blog/what-is-telecom-as-a-service
 - https://gigs.com/blog/mno-mvna-mvne-and-mvno-whats-the-difference
 - https://gigs.com/blog/untangling-oss-bss
 - https://gigs.com/blog/what-is-bss-in-telecom
 - https://gigs.com/blog/embedded-connectivity
 - https://gigs.com/blog/telecom-billing-software
 - https://gigs.com/blog/mobile-network-operator-mno
 - https://gigs.com/blog/white-label-mvno-startup-guide
 - https://gigs.com/blog/mvno-business-model
 - https://gigs.com/blog/mno-mvna-mvne-and-mvno-whats-the-difference
 - https://gigs.com/blog/mobile-virtual-network-aggregator-mvna
 - https://gigs.com/blog/white-label-mvno-startup-guide
 - https://gigs.com/blog/how-to-start-your-mvno-the-smart-way-2
 - what is a rating group: https://www.linkedin.com/pulse/what-rating-group-ggsn-gamma-analytics-0rdnc
 - diameter protocol course introduction: https://www.youtube.com/playlist?list=PLO7rrzYzv_zgVnNQPP_F95AN0nrLtSeGx
 - 5g data session end to end deep dive: https://medium.com/@anand.hv123/5g-data-session-an-end-to-end-call-flow-deep-dive-ac896df596e6
 - https://theobjective.com/espana/2026-02-12/marruecos-pegasus-movil-sanchez-viaje-marlaska-ceuta/
 - https://thehackernews.com/2026/07/researchers-report-84-flaws-in-4g-and.html

Interesting repos:

 - https://chipdiplo.ceias.eu/industry-ecosystem
 - https://antenasgsm.com/
 - https://www.nperf.com/en/map/ES/-/-/signal
 - https://github.com/calee0219/awesome-5g - A curated list of awesome 5G frameworks, libraries, software and resources.
 - https://github.com/ravens/awesome-telco - This list provides resources spanning the entire mobile network stack—from SIM cards to core network functions
 - https://github.com/freeDiameter/freeDiameter
 - https://github.com/5GOpenUPF/openupf
 - https://github.com/shotsan/5G-Repo - Extensive Information on 5G Networks.
 - https://github.com/open5Gcube/open5Gcube - open5Gcube is a Modular Framework for Mobile Network Laboratories. It builds and manages open-source mobile network stacks
 - https://github.com/aligungr/UERANSIM - open source state-of-the-art 5G UE and RAN (gNodeB) simulator.
 - https://github.com/free5gc/free5gc - The free5GC is an open-source project for 5th generation (5G) mobile core networks. Written in Golang.
 - https://github.com/omec-project - Aether is an open source 5G platform designed for the edge. It includes a cloud native Mobile Core (SD-Core) and an O-RAN compliant RIC (SD-RAN), both running on a Kubernetes-based edge cloud.
 - https://hub.docker.com/r/gradiant/open5gshttps://hub.docker.com/r/gradiant/open5gs - 
 - https://open5gs.org/
 - https://github.com/jdegre/5GC_APIs
 - https://github.com/sigscale/ocs - SigScale Online Charging System (OCS)
 - https://github.com/cgrates/cgrates - Real-time Online/Offline Charging System (OCS) for Telecom & ISP environments
 - https://github.com/Oros42/IMSI-catcher
 - https://github.com/open5gs/open5gs
 - https://github.com/open-5g/open-5g.github.io
 - https://github.com/Borjis131/docker-open5gs
 - https://github.com/open5gs
 - OpenAPI Specification Files for 3GPP 5G Core Network: https://jdegre.github.io/parser.html
 - https://www.makeuseof.com/someone-built-4g-lte-modem-using-esp32-with-no-sim/
    - https://github.com/jonathanmuller/NoModem
 - https://hackaday.com/2026/12/19/a-private-self-hosted-5g-network-on-consumer-hardware/
  
## Some notes and references

 The terms Gy and Ro typically refer to reference points and interfaces within the Diameter protocol framework used for real-time online charging in telecommunications networks (LTE and IMS). [1, 2] 
Gy and Ro Interfaces

* Ro Interface: A general 3GPP reference point for communication between a Charging Trigger Function (CTF)—such as a CSCF in IMS—and the Online Charging System (OCS).
* Gy Interface: A specific instance of the Ro reference point used specifically in the packet-switched (PS) domain. It connects the Policy and Charging Enforcement Function (PCEF) (e.g., a PDN Gateway or GGSN) to the OCS. [1, 2, 3] 

Common Procedures and Protocols
Both interfaces share functional procedures to manage credit and charging in real-time: [3, 4, 5] 

* Charging Mechanisms:
* Immediate Event Charging (IEC): Direct debiting for a specific event.
   * Event Charging with Unit Reservation (ECUR): Reserving units for a specific event before final debiting.
   * Session Charging with Unit Reservation (SCUR): Ongoing credit management for the duration of a session (e.g., a data session or call).
* Diameter Messages: They utilize standard Diameter Credit-Control Application (DCCA) messages, primarily CCR (Credit-Control-Request) and CCA (Credit-Control-Answer).
* User Handling: Includes procedures for User-Data-Update, Subscriber-Notification, and User-Data-Pull to synchronize subscriber status with charging limits. [1, 6, 7, 8, 9] 

Would you like more technical details on the Diameter AVP (Attribute-Value Pair) structures for these interfaces, or are you looking for gyroscope sensor wiring? [15] 

[1] [https://www.gl.com](https://www.gl.com/newsletter/diameter-protocol-simulator-gy-ro-interface-newsletter.html)
[2] [https://stackoverflow.com](https://stackoverflow.com/questions/23868221/what-is-the-difference-between-diameter-gy-and-ro-interface)
[3] [https://www.mobius-software.com](https://www.mobius-software.com/documentation/Mobius+Diameter/Ro+%2528application+id%253A+3%2529#:~:text=The%20Ro%20interface%20is%20used%20to%20facilitate,charging%20events%20and%20credit%20control%20in%20real%2Dtime.)
[4] [https://docs.oracle.com](https://docs.oracle.com/cd/F27846_01/docs.85/PCA/online-charging-gy-ro-reference-point.html#:~:text=The%20Ro%20reference%20point%20supports%20interaction%20between,by%20Ro%20within%20the%20common%20charging%20architecture.)
[5] [https://www.gl.com](https://www.gl.com/press-release/diameter-protocol-simulator-gy-ro-interface-press-release.html#:~:text=Mr.%20Vadaila%20further%20explained%2C%20%E2%80%9CBoth%20Gy%20and,PCEF%20%28e.g.%2C%20PDN%20GW%29%20and%20the%20OCS.)
[6] [https://www.gl.com](https://www.gl.com/press-release/diameter-protocol-simulator-gy-ro-interface-press-release.html)
[7] [https://docs.oracle.com](https://docs.oracle.com/cd/E13153_01/wlcp/wlss40/diameter/diameterro.html#:~:text=Credit%20Authorization%20with%20Direct%20Debiting%20For%20direct,account%20immediately%20after%20completing%20the%20credit%20authorization.)
[8] [https://docs.oracle.com](https://docs.oracle.com/cd/E15523_01/doc.1111/e15461/diameter_4.htm#:~:text=Both%20charging%20events%20are%20session%2Dbased%2C%20and%20require,units%20to%20the%20OCF%20upon%20service%20termination.)
[9] [https://www.scribd.com](https://www.scribd.com/document/318706878/Lte-and-Beyond-gy#:~:text=Event%20Charging%20with%20Unit%20Reservation%20%28ECUR%29%20used,charging%20needs%20separate%20reserve%20and%20commit%20actions.)

The primary specification for the Ro interface is [3GPP TS 32.299](https://www.3gpp.org/dynareport/32299.htm). [1, 2, 3] 
This technical specification, titled "Telecommunication management; Charging management; Diameter charging applications," defines the detailed protocols and message flows for both online (Ro) and offline (Rf) charging within 3GPP networks. [2, 4, 5] 
Key Technical References

* 3GPP TS 32.299: The main document specifying the Diameter-based online charging application used by the Ro interface.
* IETF RFC 4006: The Ro interface is based on the [Diameter Credit-Control Application (DCCA)](https://www.ietf.org/rfc/rfc4006.txt), though 3GPP TS 32.299 limits and extends this to meet specific telecom requirements.
* 3GPP TS 32.240: An "umbrella" specification that provides the overall charging architecture and principles for the entire 3GPP charging framework.
* 3GPP TS 32.296: Defines the Online Charging System (OCS) internal applications and interfaces. [1, 4, 6, 7, 8, 9] 

Implementation Details

* Application ID: The Ro application uses Diameter Application ID 4 (Credit-Control).
* Core Messages: It primarily utilizes CCR (Credit-Control-Request) and CCA (Credit-Control-Answer) messages to manage sessions and events.
* Deployment: It is typically used between a Charging Trigger Function (CTF), such as an IMS Call Session Control Function (CSCF), and the Online Charging Function (OCF) within the OCS. [1, 10, 11, 12, 13] 

Are you looking for specific AVP (Attribute-Value Pair) definitions within the TS 32.299 spec, or do you need help simulating Ro interface traffic?

[1] [https://docs.oracle.com](https://docs.oracle.com/en/industries/communications/converged-application-server/8.2/diameter/overview-ro-interface-support.html)
[2] [https://www.arib.or.jp](https://www.arib.or.jp/english/html/overview/doc/STD-T63v11_00/5_Appendix/Rel9/32/32299-9k0.pdf)
[3] [https://www.3gpp.org](https://www.3gpp.org/dynareport/32299.htm)
[4] [https://www.tech-invite.com](https://www.tech-invite.com/3m32/toc/tinv-3gpp-32-299_a.html)
[5] [https://www.arib.or.jp](https://www.arib.or.jp/english/html/overview/doc/STD-T63V9_21/5_Appendix/Rel6/32/32299-6c0.pdf)
[6] [https://www.3gpp.org](https://www.3gpp.org/ftp/tsg_sa/wg5_tm/TSGS5_128/SA_86/32240-g10.doc#:~:text=A%20set%20of%20TSs%20in%20the%20TS,is%20outlined%20in%20the%20following%20figure%201.1:)
[7] [https://docs.oracle.com](https://docs.oracle.com/en/industries/communications/converged-application-server/8.2/diameter/overview-ro-interface-support.html)
[8] [https://docs.oracle.com](https://docs.oracle.com/cd/E29542_01/doc.1111/e15461/diameter_4.htm)
[9] [https://www.etsi.org](https://www.etsi.org/deliver/etsi_ts/132200_132299/132296/12.03.00_60/ts_132296v120300p.pdf)
[10] [https://docs.oracle.com](https://docs.oracle.com/cd/E17645_01/doc.50/e17648/dia_diameter_ro.htm)
[11] [https://docs.oracle.com](https://docs.oracle.com/cd/E13153_01/wlcp/wlss40/diameter/diameterro.html)
[12] [https://docs.oracle.com](https://docs.oracle.com/cd/E29542_01/doc.1111/e15461/diameter_4.htm)
[13] [https://www.gl.com](https://www.gl.com/newsletter/diameter-protocol-simulator-gy-ro-interface-newsletter.html)


That is a very common way to distinguish them in practice, though technically it's more about where the trigger happens in the network architecture.
While both interfaces use the same underlying Diameter protocol (defined in 3GPP TS 32.299), they serve different parts of the network:
1. Gy Interface (Data / Packet Core)
The Gy interface is primarily used for Data (Packet Switched domain).

* Location: It sits between the PCEF (Policy and Charging Enforcement Function), usually located in the PGW (PDN Gateway) or GGSN, and the OCS (Online Charging System).
* Purpose: It monitors data volume (MBs), time, or specific service events as the user browses the web or uses apps.
* Key Focus: Volume-based and Time-based charging.

2. Ro Interface (Voice & Services / IMS)
The Ro interface is primarily used for Voice and IMS services.

* Location: It sits between the CTF (Charging Trigger Function) in the IMS core (like the S-CSCF or AS - Application Server) and the OCS.
* Purpose: It handles charging for VoLTE calls, SMS over IMS, and supplementary services (like call forwarding).
* Key Focus: Duration-based charging (minutes) and Event-based charging (per SMS).

------------------------------
Comparison Summary

| Feature | Gy Interface | Ro Interface |
|---|---|---|
| Primary Use Case | Mobile Data / Internet | VoLTE / IMS Voice / SMS |
| Network Node | PGW / GGSN (PCEF) | CSCF / AS (IMS) |
| Charging Metric | Volume (MB/GB) or Time | Duration (Seconds/Minutes) or Events |
| Protocol Base | Diameter (RFC 4006) | Diameter (RFC 4006) |

A simple way to remember it:

* Gy = Gateway (PGW) / GPRS (Legacy data).
* Ro = Real-time operations for IMS services.

Would you like to see a breakdown of the specific AVPs (Attribute-Value Pairs) that differ between a data session on Gy and a voice call on Ro?

In 3GPP telecommunications, call types are categorized by the direction of the call and the network roles involved. These types are primarily described in the [3GPP TS 32.250](https://www.etsi.org/deliver/etsi_ts/132200_132299/132250/18.00.00_60/ts_132250v180000p.pdf) (Circuit Switched domain charging) and [3GPP TS 23.018](https://www.arib.or.jp/english/html/overview/doc/STD-T63V12_30/5_Appendix/Rel12/23/23018-c20.pdf) (Basic call handling) specifications. [1, 2] 
Main Call Types

* MO (Mobile Originated): A call or message initiated by a mobile device. The user dials a number or sends a message, and the network handles the outbound traffic.
* MT (Mobile Terminated): A call or message received by a mobile device. The network delivers the traffic to the user's handset from an external source.
* MF / CF (Mobile Forwarded / Call Forwarding): A call that reaches a subscriber's number but is redirected by the network to another destination (e.g., voicemail or a different phone number).
* Roaming Call: An MO or MT call handled while the user is outside their home network (HPLMN) and connected to a visited network (VPLMN). [3, 4, 5, 6, 7] 

Where They are Described
The definitions and charging principles for these types are spread across several 3GPP technical specifications: [8] 

* 3GPP TS 32.250: Defines these types specifically for Circuit Switched (CS) domain charging (e.g., standard 2G/3G voice calls).
* 3GPP TS 32.260: Describes equivalent types for IMS (IP Multimedia Subsystem) charging, which includes VoLTE and video calls.
* 3GPP TS 32.274: Covers the SMS specific versions (SMS-MO and SMS-MT).
* 3GPP TS 23.018: Provides the technical realization and message flows for how MO and MT calls are actually processed in the core network. [1, 3, 9] 

[1] [https://www.3gpp.org](https://www.3gpp.org/ftp/tsg_sa/wg5_tm/TSGS5_76/_specs_for_checking/32270-a00.doc)
[2] [https://www.arib.or.jp](https://www.arib.or.jp/english/html/overview/doc/STD-T63V12_30/5_Appendix/Rel12/23/23018-c20.pdf)
[3] [https://www.arib.or.jp](https://www.arib.or.jp/english/html/overview/doc/STD-T63V12_30/5_Appendix/Rel12/23/23018-c20.pdf)
[4] [https://www.bandwidth.com](https://www.bandwidth.com/glossary/mt-sms-mobile-terminated-messages/)
[5] [https://www.3gpp.org](https://www.3gpp.org/ftp/tsg_sa/wg5_tm/tsgs5_76/_specs_for_checking/32298-970.doc)
[6] [https://www.3gpp.org](https://www.3gpp.org/ftp/tsg_sa/wg5_tm/tsgs5_68/_specs_for_checking/32251-880.doc)
[7] [https://www.horisen.com](https://www.horisen.com/mo-vs-mt-messaging-what-is-the-difference/)
[8] [https://www.3gpp.org](https://www.3gpp.org/ftp/tsg_sa/wg5_tm/tsgs5_68/_specs_for_checking/32273-920.doc)
[9] [https://www.etsi.org](https://www.etsi.org/deliver/etsi_ts/132200_132299/132278/13.00.01_60/ts_132278v130001p.pdf)

---

The GPRS Tunneling Protocol (GTP) is an IP-based protocol suite used in GSM, UMTS, 4G LTE, and 5G networks to create, manage, and terminate user sessions, allowing mobile devices to maintain a consistent Internet IP address while moving across different base stations. It works by encapsulating user data packets (user plane) and control messages (control plane) inside tunnels—typically via UDP—between the radio access network and the core network. 

### Key Components of GTP
GTP-C (Control Plane): Used for signaling between support nodes (SGSN/GGSN in 3G, SGW/PGW in 4G) to create, modify, or delete tunnels and manage session contexts.
GTP-U (User Plane): Responsible for encapsulating and tunneling user data (IP packets) between the radio network and the core network, often using Tunnel Endpoint Identifiers (TEID) for identification.
GTP' (GTP Prime): Used to transfer charging data from GSN nodes to the Charging Gateway Function (CGF). 
Valid8.com

### How GTP Works
Tunnel Establishment: When a device attaches to the network, GTP-C signaling establishes a tunnel (or "PDP context") between the access point (SGSN/SGW) and the gateway (GGSN/PGW).
Encapsulation: User IP data packets are wrapped inside a GTP header, which is then placed inside a UDP/IP header (often called "IP-in-IP" tunneling).
Tunnel Routing: The packets are routed through the operator's private backbone network, with the tunnel endpoint identifier ensuring the data reaches the correct user session.
Decapsulation: The terminating node (e.g., GGSN) removes the GTP header and sends the original user packet to the internet. 
Juniper Networks

### Key Benefits
Mobility Management: Enables seamless handover and mobility, allowing the user's IP to remain the same while their location changes.
Separation of Traffic: Segregates user data plane traffic from control traffic.
Simplified Roaming: Facilitates routing data between visited networks and the home network. 
Palo Alto Networks | TechDocs

GTPv2 is standard in 4G LTE, while 5G continues to use GTP-U for user data transport, emphasizing its crucial role in modern telecommunications infrastructure

---

A 5G session, specifically a PDU (Protocol Data Unit) Session, is the end-to-end data connection between a 5G user device (smartphone, IoT sensor) and a data network, such as the internet or an enterprise network, according to 3GLTEInfo. It acts as a dedicated, secure, and QoS-configured tunnel for transmitting data in 5G standalone networks. 
Medium

### Key components of a 5G session include:
Session Establishment: The user device (UE) sends a request to the Access and Mobility Management Function (AMF) to start a session.
SMF Management: The Session Management Function (SMF) assigns an IP address (or Ethernet context) to the UE and manages session life cycles, as detailed on Techplayon.
User Plane Function (UPF): The session connects the user to a specific UPF to handle user-plane traffic.
Network Slicing: 5G sessions can use different slices (e.g., one for internet, another for factory automation). 


### Key Aspects:
Persistent Connectivity: It acts as the 5G equivalent of a 4G LTE bearer, ensuring data connectivity with specific quality of service (QoS) constraints.
Types: 5G sessions can support IPv4, IPv6, Ethernet, or unstructured (non-IP) data, enabling tailored IoT connections.
Lifecycle: The SMF establishes, modifies, and releases these sessions, supporting efficient resource usage, according to this YouTube video. 
https://youtu.be/WR_fpFVuilg?si=SJ0hfuNj_RznHlRH

---
