# TU BSc CSIT --- Semester V

# CSC331: Wireless Networking

**Complete Course Syllabus --- Theory and Practical**

------------------------------------------------------------------------

## Course Information

  Item                   Details
  ---------------------- -----------------------------------------------
  Curriculum reference   TU BSc CSIT Curriculum, 2079
  Course code            CSC331
  Semester               Fifth
  Course title           Wireless Networking
  Course nature          Theory and Laboratory
  Credit hours           3
  Theory workload        45 lecture hours
  Full marks             100 (Theory: 60, Internal: 20, Practical: 20)
  Pass marks             Theory: 24, Internal: 8, Practical: 8

> **Curriculum note:** This document presents the CSC331 syllabus in an
> organized Markdown format. For examinations and official course
> requirements, verify the curriculum applicable to your admission batch
> and check for updates from TU/IoST or your campus.

## 1. Course Description

This course familiarizes students with wireless channels, communication
techniques, cellular communications, mobile networks, transport-layer
issues, and advanced wireless networking technologies.

## 2. Course Objectives

After completing this course, students should be able to:

1.  Understand the principles of wireless communication and networking.
2.  Explain wireless channels and the challenges of wireless
    transmission.
3.  Describe major wireless communication techniques and cellular
    network concepts.
4.  Understand mobility management and mobile networking protocols.
5.  Identify modern wireless technologies and explain their
    applications.

------------------------------------------------------------------------

# Part A --- Theory Syllabus

## Unit 1: Introduction --- 4 Hours

### 1.1 History and Challenges of Wireless Communications

-   History and evolution of wireless communications.
-   Challenges of wireless communication.

### 1.2 WLAN Technologies

-   Infrared.
-   UHF narrowband.
-   Spread spectrum.

### 1.3 Wireless Communication Standards

-   Wireless communication standards and their applications.

## Unit 2: Wireless Channel Characterization --- 4 Hours

-   Multipath propagation environment.
-   Linear Time-Invariant (LTI) channel model.
-   Channel correlation function.
-   Large-scale path loss.
-   Small-scale multipath fading.

## Unit 3: Wireless Communication Techniques --- 12 Hours

### 3.1 Transmission Techniques

-   Introduction to bandpass transmission.
-   Signal space and decision regions.
-   Digital modulation.
-   Power spectral density.

### 3.2 Receiver Techniques

-   Introduction to fading dispersive channels.
-   Channel impairment mitigation techniques.
-   Diversity.
-   Channel equalization.

### 3.3 Multiple Access Technologies

-   Conflict-free multiple access technologies.
-   Spectral efficiencies.

## Unit 4: Fundamentals of Cellular Communications --- 5 Hours

-   Spectrum reuse and re-farming.
-   Cell cluster concept.
-   Co-channel and adjacent-channel interference.
-   Cell-site call blocking and delay.
-   Channel allocation strategies.

## Unit 5: Mobility Management in Wireless Networks --- 6 Hours

-   Introduction to mobility management.
-   Call admission control.
-   Handoff management.
-   Location management for cellular and Personal Communications
    Services (PCS) networks.
-   Traffic calculation.

## Unit 6: Overview of Mobile Network and Transport Layer --- 8 Hours

### 6.1 Mobile IP

-   IP packet delivery.
-   Agent discovery.
-   Tunneling and encapsulation.

### 6.2 IPv6

-   IPv6 as the network layer in the Internet.

### 6.3 Mobile IP and Session Initiation Protocol

-   Session Initiation Protocol (SIP) in mobile environments.

### 6.4 Wireless Application Protocol

-   Wireless Application Protocol (WAP).

### 6.5 Mobile Routing Protocols

-   Destination-Sequenced Distance Vector (DSDV).
-   Ad hoc On-Demand Distance Vector (AODV).
-   Dynamic Source Routing (DSR).

### 6.6 Classical TCP Improvements

-   Mobile TCP.
-   Timeout freezing.
-   Selective retransmission.

## Unit 7: Advances in Wireless Networking --- 6 Hours

### 7.1 Fourth-Generation (4G) Networks

-   Features.
-   Challenges.
-   Applications.

### 7.2 Overview of 4G Technologies

-   Multicarrier modulation.
-   Smart antenna techniques.
-   Adaptive modulation.
-   Cognitive radio.

### 7.3 Fifth-Generation (5G) Networks

-   Introduction to 5G and its vision.

### 7.4 Wireless Network Virtualization

-   Introduction to wireless network virtualization.

### 7.5 Wireless Sensor Networks and RFID

-   Concepts of Wireless Sensor Networks (WSN).
-   Radio Frequency Identification (RFID).

### 7.6 Optical Communication

-   Introduction to Light Fidelity (Li-Fi).

### 7.7 Software-Defined Wireless Networks

-   Introduction to Software-Defined Wireless Networks.

### 7.8 Open BTS and Open Cellular Networks

-   Concepts of Open BTS.
-   Open Cellular Networks.

------------------------------------------------------------------------

# Part B --- Laboratory Syllabus

The course includes the following seven practical exercises:

1.  Implement Direct-Sequence Spread Spectrum (DSSS), channel coding,
    and line coding using MATLAB or an equivalent tool.
2.  Analyze WiMAX/Wi-Fi network performance using NetSim or an
    equivalent simulation tool.
3.  Develop a Quadrature Phase Shift Keying (QPSK) detector and study
    the relationship between Bit Error Rate (BER) and Signal-to-Noise
    Ratio (SNR).
4.  Implement various pulse-shaping filters used in wireless
    communication.
5.  Implement wireless routing protocols: DSDV and AODV.
6.  Create IPv6-based ad hoc and infrastructure wireless network
    environments, and evaluate connectivity, delay, latency, and
    throughput.
7.  Explore Contiki OS and implement Internet of Things (IoT) / Wireless
    Sensor Networks (WSN).

------------------------------------------------------------------------

# Part C --- Important Acronyms and Abbreviations

  Acronym   Full form
  --------- ---------------------------------------
  WLAN      Wireless Local Area Network
  UHF       Ultra High Frequency
  LTI       Linear Time-Invariant
  IP        Internet Protocol
  IPv6      Internet Protocol version 6
  SIP       Session Initiation Protocol
  WAP       Wireless Application Protocol
  DSDV      Destination-Sequenced Distance Vector
  AODV      Ad hoc On-Demand Distance Vector
  DSR       Dynamic Source Routing
  TCP       Transmission Control Protocol
  DSSS      Direct-Sequence Spread Spectrum
  QPSK      Quadrature Phase Shift Keying
  BER       Bit Error Rate
  SNR       Signal-to-Noise Ratio
  WSN       Wireless Sensor Network
  RFID      Radio Frequency Identification
  Li-Fi     Light Fidelity
  IoT       Internet of Things
  4G        Fourth Generation
  5G        Fifth Generation
  PCS       Personal Communications Services

------------------------------------------------------------------------

# Part D --- Suggested Study Sequence

> The following is a suggested learning sequence for building
> understanding. It is not an official TU examination priority or
> marking scheme.

  ------------------------------------------------------------------------
               Suggested order Unit                  Study focus
  ---------------------------- --------------------- ---------------------
                             1 Unit 1 ---            Build the foundation
                               Introduction          of wireless
                                                     networking.

                             2 Unit 2 --- Wireless   Understand signal
                               Channel               propagation, path
                               Characterization      loss, and fading.

                             3 Unit 3 --- Wireless   Study modulation,
                               Communication         receivers, diversity,
                               Techniques            equalization, and
                                                     multiple access.

                             4 Unit 6 --- Mobile     Focus on Mobile IP,
                               Network and Transport IPv6, DSDV, AODV,
                               Layer                 DSR, and TCP
                                                     improvements.

                             5 Unit 4 --- Cellular   Learn spectrum reuse,
                               Communications        interference, and
                                                     channel allocation.

                             6 Unit 5 --- Mobility   Understand handoff,
                               Management            call admission, and
                                                     location management.

                             7 Unit 7 --- Advances   Study 4G, 5G, WSN,
                               in Wireless           RFID, Li-Fi, and
                               Networking            software-defined
                                                     wireless networks.
  ------------------------------------------------------------------------

## Topics to Explore Further for Backend and Systems Engineering

-   IP packet delivery and IPv6.
-   Routing concepts and the DSDV, AODV, and DSR protocols.
-   TCP behavior and improvements over wireless links.
-   Latency, throughput, packet loss, and network performance.
-   Wireless network virtualization and software-defined networking.

These topics help build networking knowledge relevant to backend and
distributed systems. They do not replace dedicated study of computer
networks, operating systems, or distributed systems.

------------------------------------------------------------------------

# Part E --- Recommended Textbooks

1.  **Vijay Garg**, *Wireless Communications and Networking*, First
    Edition, Elsevier, 2007.
2.  **John W. Mark and Weihua Zhuang**, *Wireless Communications and
    Networking*, Prentice Hall of India, 2005.
3.  **Jochen Schiller**, *Mobile Communications*, Second Edition,
    Pearson Education, 2012.
4.  **Simon Haykin, Michael Moher, and David Koilpillai**, *Modern
    Wireless Communications*, First Edition, Pearson Education, 2013.

------------------------------------------------------------------------

# Part F --- Curriculum Verification

Use the TU/Institute of Science and Technology (IoST) curriculum
applicable to your admission batch as the authoritative reference.
Confirm the latest course outline, assessment scheme, and laboratory
requirements with your campus.

------------------------------------------------------------------------

## Course Identification

-   **Program:** BSc CSIT
-   **Semester:** Fifth
-   **Course code:** CSC331
-   **Course title:** Wireless Networking
