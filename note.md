
# CSC331: WIRELESS NETWORKING
## Complete Exam-Oriented Notes
### TU BSc CSIT — Fifth Semester | Curriculum 2079

---

# TABLE OF CONTENTS

1. [Unit 1: Introduction to Wireless Communication](#unit-1-introduction-to-wireless-communication)
2. [Unit 2: Wireless Channel Characterization](#unit-2-wireless-channel-characterization)
3. [Unit 3: Wireless Communication Techniques](#unit-3-wireless-communication-techniques)
4. [Unit 4: Fundamentals of Cellular Communication](#unit-4-fundamentals-of-cellular-communication)
5. [Unit 5: Mobility Management](#unit-5-mobility-management)
6. [Unit 6: Mobile Network and Transport Layer](#unit-6-mobile-network-and-transport-layer)
7. [Unit 7: Advances in Wireless Networking](#unit-7-advances-in-wireless-networking)
8. [Laboratory Works](#laboratory-works)
9. [Important Formula Sheet](#important-formula-sheet)
10. [Important Comparisons](#important-comparisons)
11. [Exam Preparation Guide](#exam-preparation-guide)
12. [Glossary](#glossary)

---

# UNIT 1: INTRODUCTION TO WIRELESS COMMUNICATION

## 1.1 Introduction to Wireless Communication

### Definition

Wireless communication is the transmission of information between two or more devices without using a physical wired connection.

It uses electromagnetic waves, such as radio waves, microwaves, infrared, or optical signals, to transfer information through free space.

Examples:
- Mobile phone communication.
- Wi-Fi networks.
- Bluetooth communication.
- Satellite communication.
- Wireless sensor networks.
- Radio and television broadcasting.

### Basic Working Principle

A wireless communication system generally consists of:

1. Information source
2. Transmitter
3. Antenna
4. Wireless channel
5. Receiving antenna
6. Receiver
7. Destination

### Basic Architecture

```text
+----------------+       +------------------+
| Information    | ----> | Transmitter      |
| Source         |       | (Encoding,       |
+----------------+       | Modulation)      |
                         +--------+---------+
                                  |
                                  v
                         +------------------+
                         | Transmitting     |
                         | Antenna          |
                         +--------+---------+
                                  |
                                  v
                    ~~~~~~~~~~~~~~~~~~~~~~~~~
                    ~   Wireless Channel    ~
                    ~  Noise, Fading,        ~
                    ~  Interference          ~
                    ~~~~~~~~~~~~~~~~~~~~~~~~~
                                  |
                                  v
                         +------------------+
                         | Receiving        |
                         | Antenna          |
                         +--------+---------+
                                  |
                                  v
                         +------------------+
                         | Receiver         |
                         | (Demodulation,   |
                         | Decoding)        |
                         +--------+---------+
                                  |
                                  v
                         +------------------+
                         | Destination      |
                         +------------------+
```

### Explanation of Components

**1. Information Source**

Generates the information that needs to be transmitted.

Examples: Voice, video, text, images, and sensor readings.

**2. Transmitter**

Converts the information into a suitable signal for transmission.

Major operations:
- Source encoding.
- Channel encoding.
- Modulation.
- Frequency conversion.
- Power amplification.

**3. Antenna**

Converts electrical signals into electromagnetic waves during transmission and electromagnetic waves into electrical signals during reception.

**4. Wireless Channel**

The medium through which electromagnetic waves travel.

It may introduce:
- Noise.
- Attenuation.
- Interference.
- Reflection.
- Diffraction.
- Scattering.
- Fading.

**5. Receiver**

Receives the transmitted signal and attempts to recover the original information.

Major operations:
- Filtering.
- Amplification.
- Demodulation.
- Channel decoding.
- Source decoding.

**6. Destination**

The final device or application that receives the information.

---

## 1.2 Evolution of Wireless Communication

Wireless communication has evolved from basic voice transmission to high-speed mobile broadband and intelligent connected systems.

### Generations of Mobile Communication

| Generation | Main Technology | Main Service | Major Characteristics |
|---|---|---|---|
| 1G | Analog cellular | Voice | Analog signals, low security |
| 2G | GSM, IS-95 | Digital voice, SMS | Digital transmission, encryption |
| 2.5G | GPRS, EDGE | Basic internet | Packet data services |
| 3G | UMTS, CDMA2000 | Mobile internet | Higher data rates, multimedia |
| 4G | LTE, LTE-Advanced | Broadband internet | All-IP architecture, high speed |
| 5G | 5G NR | Advanced broadband and IoT | High capacity, low-latency potential |

### 1G — First Generation

1G was the first generation of cellular mobile communication.

Characteristics:
- Used analog communication.
- Mainly supported voice calls.
- Had limited capacity.
- Offered poor security.
- Had relatively large and expensive mobile devices.

Limitations:
- Low voice quality.
- Vulnerable to interception.
- Limited spectrum efficiency.
- No native digital data services.

### 2G — Second Generation

2G introduced digital cellular communication.

Major technologies:
- GSM: Global System for Mobile Communications.
- IS-95: A CDMA-based digital cellular system.

Features:
- Digital voice communication.
- SMS.
- Better spectral efficiency than 1G.
- Improved security.
- Better voice quality.
- Support for limited data services.

### 2.5G — GPRS and EDGE

2.5G represents intermediate improvements between 2G and 3G.

GPRS:
- General Packet Radio Service.
- Introduced packet-based data communication.
- Allowed users to access internet services.

EDGE:
- Enhanced Data Rates for GSM Evolution.
- Improved data transmission rates over GSM/GPRS systems.

### 3G — Third Generation

3G introduced improved mobile internet and multimedia services.

Features:
- Higher data rates.
- Video calling.
- Mobile internet.
- Multimedia messaging.
- Better support for simultaneous voice and data services.

Major technologies:
- UMTS.
- WCDMA.
- CDMA2000.

### 4G — Fourth Generation

4G provides high-speed mobile broadband using an IP-based network architecture.

Features:
- High data rates.
- Low latency compared with earlier generations.
- IP-based services.
- HD video streaming.
- Online gaming.
- Video conferencing.
- Improved spectral efficiency.

LTE is a major 4G technology.

### 5G — Fifth Generation

5G is designed to support high-capacity broadband, massive device connectivity, and services requiring reliable low-latency communication.

Major features:
- Enhanced Mobile Broadband (eMBB).
- Ultra-Reliable Low-Latency Communications (URLLC).
- Massive Machine-Type Communications (mMTC).
- Network slicing.
- Massive MIMO.
- Beamforming.
- Flexible network architecture.

Applications:
- Smart cities.
- Industrial automation.
- Connected vehicles.
- Remote monitoring.
- IoT systems.
- AR and VR applications.

**Important:** The actual speed and latency of a network depend on spectrum, deployment, signal conditions, device capability, network load, and operator configuration. A technology generation does not guarantee a fixed speed everywhere.

---

## 1.3 Challenges in Wireless Communication Networks

Wireless communication faces several technical challenges because signals travel through an uncontrolled physical environment.

### 1. Limited Spectrum

Radio frequency spectrum is a limited natural resource.

Many users and applications must share available frequencies.

Problems:
- Congestion.
- Interference.
- Limited bandwidth.
- High demand in urban areas.

Solutions:
- Frequency reuse.
- Efficient modulation.
- Spectrum sharing.
- Cognitive radio.
- Better scheduling.

### 2. Noise

Noise is an unwanted electrical or electromagnetic disturbance that affects the transmitted signal.

Examples:
- Thermal noise.
- Atmospheric noise.
- Electronic device noise.

Effect:
- Reduces signal quality.
- Increases bit errors.
- Reduces communication reliability.

### 3. Interference

Interference occurs when unwanted signals affect the desired communication signal.

Sources:
- Other wireless devices.
- Nearby transmitters.
- Adjacent channels.
- Other networks using overlapping frequencies.

Solutions:
- Channel planning.
- Frequency separation.
- Power control.
- Filtering.
- Interference coordination.

### 4. Multipath Propagation

Wireless signals may travel through multiple paths because of reflection, diffraction, and scattering.

The receiver may receive several delayed copies of the same transmitted signal.

Effects:
- Signal fading.
- Inter-symbol interference.
- Phase distortion.
- Reduced communication quality.

### 5. Mobility

Users move while communicating.

The network must maintain connectivity when a device moves between cells or access points.

Challenges:
- Handover.
- Location tracking.
- Changing signal strength.
- Changing channel conditions.

### 6. Security

Wireless signals travel through open space and may be accessible to nearby devices.

Security threats:
- Eavesdropping.
- Unauthorized access.
- Spoofing.
- Denial-of-service attacks.
- Rogue access points.

Solutions:
- Encryption.
- Authentication.
- Secure key management.
- Access control.
- Secure network configuration.

### 7. Power Consumption

Mobile devices generally operate using batteries.

Wireless communication consumes power during:
- Signal transmission.
- Signal reception.
- Scanning.
- Network synchronization.

Solutions:
- Power control.
- Sleep scheduling.
- Efficient protocols.
- Low-power communication technologies.

### 8. Variable Channel Conditions

Wireless channel quality changes due to:
- Distance.
- Obstacles.
- Weather and environmental conditions.
- User movement.
- Interference.
- Network congestion.

Therefore, wireless systems require adaptive techniques.

### 9. Quality of Service (QoS)

Different applications require different network characteristics.

Examples:

| Application | Important Requirement |
|---|---|
| Voice call | Low delay |
| Video streaming | High throughput |
| Online gaming | Low latency |
| File download | High throughput |
| IoT sensor | Low power |
| Emergency communication | High reliability |

### Exam Answer: Challenges of Wireless Communication

Wireless communication faces challenges such as limited spectrum, noise, interference, multipath fading, mobility, security, power consumption, and changing channel conditions. These challenges affect data rate, reliability, coverage, and quality of service. Techniques such as frequency reuse, diversity, equalization, adaptive modulation, encryption, and power control are used to reduce their effects.

---

## 1.4 Wireless LAN Technologies

A Wireless Local Area Network (WLAN) connects devices within a limited geographical area without requiring physical Ethernet cables for every device.

Wi-Fi is the most widely used WLAN technology.

Examples:
- Home Wi-Fi.
- Office wireless networks.
- College campus networks.
- Public Wi-Fi hotspots.

### Basic WLAN Architecture

```text
       Laptop
          |
       Smartphone
          |
          v
   +----------------+
   | Wireless       |
   | Access Point   |
   +--------+-------+
            |
            v
      Wired LAN
            |
            v
        Internet
```

### Types of WLAN Configurations

**1. Infrastructure Mode**

Devices communicate through an Access Point (AP).

```text
Laptop ------\
              \
Phone --------> Access Point ------ Router ------ Internet
              /
Tablet -------/
```

Advantages:
- Centralized management.
- Easier security administration.
- Internet sharing.
- Better network management.

**2. Ad Hoc Mode**

Devices communicate directly without requiring a central access point.

```text
+----------+        +----------+
| Device A | <----> | Device B |
+----------+        +----------+
      ^                   ^
      |                   |
      +------> +----------+
               | Device C |
               +----------+
```

Advantages:
- Simple setup.
- No central AP required.
- Useful for temporary networks.

Limitations:
- Limited management.
- Limited scalability.
- Routing may be difficult when devices move.

---

## 1.5 Wireless LAN Technologies: Infrared, UHF Narrowband and Spread Spectrum

### A. Infrared Communication

Infrared communication uses infrared electromagnetic radiation to transmit information.

Characteristics:
- Usually operates over short distances.
- Often requires line-of-sight or a suitable reflected path.
- Does not normally pass through walls.
- Can be useful in indoor environments.

Advantages:
- No radio-frequency spectrum requirement.
- Limited interference between rooms.
- Suitable for short-range communication.

Disadvantages:
- Limited range.
- Obstacles can block signals.
- Sunlight and other infrared sources may interfere.

Applications:
- Television remote controls.
- Short-range device communication.
- Infrared sensors.

### B. UHF Narrowband Communication

UHF stands for Ultra High Frequency.

The UHF band generally covers 300 MHz to 3 GHz.

Narrowband communication uses a relatively small frequency bandwidth for a communication channel.

Characteristics:
- Uses a specific assigned frequency channel.
- May use frequency modulation or other modulation techniques.
- Can support communication over considerable distances depending on power, antenna, terrain, and frequency.

Advantages:
- Relatively simple receiver design.
- Predictable channel allocation.
- Useful for dedicated communication systems.

Disadvantages:
- Requires frequency coordination.
- Interference can occur if channels are poorly planned.
- Limited channel capacity.

Applications:
- Two-way radio systems.
- Some mobile communication systems.
- Wireless telemetry.

### C. Spread Spectrum Communication

Spread spectrum is a technique in which a signal is transmitted over a bandwidth wider than the minimum bandwidth required by the original information.

The spreading is controlled by a code or hopping pattern.

Main purposes:
- Resistance to interference.
- Improved robustness.
- Reduced effect of narrowband interference.
- Support for multiple users in certain systems.

Two major techniques:

1. Direct Sequence Spread Spectrum (DSSS).
2. Frequency Hopping Spread Spectrum (FHSS).

#### Direct Sequence Spread Spectrum (DSSS)

DSSS multiplies the original data signal by a higher-rate pseudorandom spreading sequence.

```text
Original Data
     |
     v
+------------+
| Spreading  | <--- Pseudorandom Code
| Operation  |
+------------+
     |
     v
Wideband Signal
     |
     v
Wireless Channel
     |
     v
Despreading using matching code
     |
     v
Recovered Data
```

Example:

Suppose a data bit is represented as +1 and the spreading code is:

```text
+1, -1, +1, +1
```

The spread representation of the bit is:

```text
+1, -1, +1, +1
```

If the original bit were -1, the spread representation would be:

```text
-1, +1, -1, -1
```

The receiver uses the same synchronized code to recover the original bit.

Advantages:
- Resistance to narrowband interference.
- Improved robustness against some forms of interference.
- Supports code-based user separation.

Disadvantages:
- Requires code synchronization.
- Requires additional bandwidth.
- Multiple users can still interfere.

#### Frequency Hopping Spread Spectrum (FHSS)

FHSS rapidly changes the carrier frequency according to a predetermined pseudorandom hopping sequence.

```text
Time  ----->

Slot 1    Slot 2    Slot 3    Slot 4
  |         |         |         |
Freq A    Freq C    Freq B    Freq D
```

Advantages:
- Reduces the effect of narrowband interference.
- Can make communication more robust in certain environments.
- Supports frequency diversity.

Disadvantages:
- Requires synchronization.
- Requires frequency hopping coordination.
- Performance depends on hopping pattern and channel conditions.

### DSSS vs FHSS

| DSSS | FHSS |
|---|---|
| Spreads signal using a code | Changes carrier frequency |
| Uses a wider bandwidth simultaneously | Uses different frequencies over time |
| Requires code synchronization | Requires hopping synchronization |
| Despreading is performed at receiver | Receiver follows hopping sequence |
| Used in some WLAN and communication systems | Used in some Bluetooth and radio systems |

---

## 1.6 Wireless Communication Standards

A wireless standard defines rules for communication between compatible devices.

It may specify:
- Frequency bands.
- Modulation methods.
- Data rates.
- Channel access.
- Security.
- Network architecture.
- Frame formats.

### Important Wireless Standards

| Standard | Technology | Main Use |
|---|---|---|
| IEEE 802.11 | Wi-Fi | Wireless LAN |
| IEEE 802.15.1 | Bluetooth-related historical standard | Wireless PAN |
| IEEE 802.15.4 | Low-rate WPAN | Zigbee and sensor networks |
| IEEE 802.16 | WiMAX | Broadband wireless access |
| 3GPP LTE | 4G cellular | Mobile broadband |
| 3GPP 5G NR | 5G cellular | Advanced mobile communication |

### IEEE 802.11

IEEE 802.11 defines WLAN communication standards commonly known as Wi-Fi.

Important versions:

| Version | General Description |
|---|---|
| 802.11b | Early Wi-Fi, 2.4 GHz |
| 802.11a | Wi-Fi, 5 GHz |
| 802.11g | Improved 2.4 GHz Wi-Fi |
| 802.11n | Wi-Fi 4, introduced MIMO |
| 802.11ac | Wi-Fi 5, mainly 5 GHz |
| 802.11ax | Wi-Fi 6/6E, improved efficiency |

The exact frequency support depends on the version, region, and regulatory rules.

### WiMAX

WiMAX stands for Worldwide Interoperability for Microwave Access.

It is based on the IEEE 802.16 family of standards.

Features:
- Broadband wireless access.
- Long-range connectivity.
- Point-to-multipoint communication.
- Support for fixed and mobile broadband configurations.

### Wi-Fi vs WiMAX

| Wi-Fi | WiMAX |
|---|---|
| Based on IEEE 802.11 | Based on IEEE 802.16 |
| Primarily WLAN | Broadband wireless access |
| Usually covers a home, office, or campus area | Designed for wider-area access |
| Commonly uses access points | Uses base stations |
| Common in local networks | Historically used for metropolitan broadband deployments |

### Important Questions — Unit 1

1. Define wireless communication and explain its architecture.
2. Explain the evolution of wireless communication from 1G to 5G.
3. Explain the major challenges of wireless communication.
4. Differentiate between infrastructure and ad hoc WLAN.
5. Explain infrared, UHF narrowband, and spread spectrum communication.
6. Explain DSSS and FHSS with diagrams.
7. Differentiate between DSSS and FHSS.
8. Explain IEEE 802.11 and IEEE 802.16.
9. Differentiate between Wi-Fi and WiMAX.

---

# UNIT 2: WIRELESS CHANNEL CHARACTERIZATION

## 2.1 Introduction to Wireless Channel

A wireless channel is the physical medium through which electromagnetic signals travel from a transmitter to a receiver.

Unlike a wired channel, a wireless channel is affected by the surrounding environment.

Signal characteristics can change due to:
- Distance.
- Buildings.
- Trees.
- Vehicles.
- Human movement.
- Reflection.
- Diffraction.
- Scattering.
- Doppler effect.

Wireless channel characterization means studying and mathematically describing how a wireless channel affects a transmitted signal.

### Main Effects of Wireless Channel

1. Path loss.
2. Shadowing.
3. Multipath propagation.
4. Small-scale fading.
5. Doppler shift.
6. Noise and interference.

---

## 2.2 Multipath Propagation Environment

### Definition

Multipath propagation is a phenomenon in which a transmitted wireless signal reaches the receiver through multiple paths because of reflection, diffraction, and scattering.

A single transmitted signal may arrive at the receiver as several delayed copies.

### Causes of Multipath

**1. Reflection**

Occurs when a radio wave strikes a large surface such as:
- Buildings.
- Walls.
- Ground.
- Metal surfaces.

The signal changes direction after reflection.

**2. Diffraction**

Diffraction occurs when radio waves bend around obstacles or pass through openings.

It helps signals reach locations that are not in direct line-of-sight.

**3. Scattering**

Scattering occurs when radio waves encounter small or irregular objects.

Examples:
- Leaves.
- Street signs.
- Rough surfaces.
- Small objects.

### Multipath Diagram

```text
                     Reflection
                +-------------------+
                |                   |
                v                   |
          +-----------+             |
          | Building  |             |
          +-----------+             |
                \                   |
                 \                  |
                  \                 |
                   \                |
                    v               |
+------------+                  +-----------+
| Transmitter| ---------------->| Receiver  |
+------------+   Direct Path    +-----------+
                    ^
                    |
              Scattered Path
                    ^
                    |
             Trees / Objects
```

### Effects of Multipath Propagation

- Signal strength may increase or decrease.
- Different signal copies may arrive at different times.
- Signals may combine constructively or destructively.
- Inter-symbol interference may occur.
- Communication reliability may decrease.

### Constructive and Destructive Interference

**Constructive interference**

Occurs when received signal components combine in a way that increases the resultant signal amplitude.

**Destructive interference**

Occurs when signal components combine in a way that decreases the resultant amplitude.

---

## 2.3 Small-Scale Fading

### Definition

Small-scale fading refers to rapid fluctuations in the received signal amplitude, phase, or strength over short distances or short periods of time.

It is mainly caused by multipath propagation and relative movement between transmitter and receiver.

### Causes

1. Multipath propagation.
2. Movement of mobile devices.
3. Doppler shift.
4. Changing phase relationships between received signal components.

### Types of Small-Scale Fading

Small-scale fading can be classified according to delay spread and Doppler spread.

#### A. Based on Delay Spread

**1. Flat Fading**

Flat fading occurs when the wireless channel affects all frequency components of the transmitted signal approximately equally.

Condition:

```text
Signal Bandwidth << Coherence Bandwidth
```

Characteristics:
- All frequency components experience similar fading.
- The signal amplitude may change.
- Significant frequency-selective distortion does not occur.

**2. Frequency-Selective Fading**

Frequency-selective fading occurs when different frequency components experience different levels of attenuation and phase change.

Condition:

```text
Signal Bandwidth > Coherence Bandwidth
```

Characteristics:
- Different parts of the signal are affected differently.
- Multipath delay spread is significant.
- Inter-symbol interference may occur.
- Equalization may be required.

#### B. Based on Doppler Spread

**1. Slow Fading**

Slow fading occurs when channel conditions change slowly compared with the transmitted signal's symbol duration.

Characteristics:
- Channel remains approximately constant over several symbols.
- Usually associated with low relative movement or slow environmental changes.

**2. Fast Fading**

Fast fading occurs when channel conditions change rapidly compared with the symbol duration.

Characteristics:
- Rapid variation in signal amplitude and phase.
- Usually associated with higher Doppler spread.
- Can affect symbol detection.

### Comparison

| Flat Fading | Frequency-Selective Fading |
|---|---|
| Affects signal frequencies approximately equally | Affects different frequencies differently |
| Signal bandwidth is smaller than coherence bandwidth | Signal bandwidth exceeds coherence bandwidth |
| Usually no significant ISI from delay dispersion | ISI may occur |
| Simpler equalization requirements | Equalization may be necessary |

| Slow Fading | Fast Fading |
|---|---|
| Channel changes slowly | Channel changes rapidly |
| Low Doppler spread | High Doppler spread |
| Channel remains stable over many symbols | Channel may change within a short symbol interval |
| Suitable for slow-moving or stationary conditions | Common in rapidly changing mobile conditions |

---

## 2.4 Linear Time-Invariant and Time-Variant Channel Models

### Linear Time-Invariant (LTI) System

A system is linear if it satisfies:
- Additivity.
- Homogeneity.

A system is time-invariant if its characteristics do not change with time.

For an LTI system:

```text
y(t) = x(t) * h(t)
```

Where:

- x(t) = Input signal.
- h(t) = Impulse response.
- y(t) = Output signal.
- * = Convolution.

Mathematically:

```text
y(t) = ∫ x(τ)h(t - τ)dτ
```

For a discrete-time system:

```text
y[n] = Σ x[k]h[n-k]
```

### Linear Time-Variant (LTV) Channel

A wireless channel is often time-variant because the environment and relative positions of devices may change.

Its impulse response depends on both time and delay.

```text
y(t) = ∫ h(t,τ)x(t-τ)dτ
```

Where:
- x(t) = Transmitted signal.
- h(t,τ) = Time-varying channel impulse response.
- y(t) = Received signal.
- τ = Propagation delay.

### LTI vs LTV

| LTI | LTV |
|---|---|
| System characteristics remain constant with time | System characteristics change with time |
| Impulse response depends only on delay | Impulse response depends on time and delay |
| Common in fixed linear systems | Common model for mobile wireless channels |
| Easier to analyze | More complex to analyze |

**Exam point:** A wireless channel can sometimes be approximated as LTI over a sufficiently short interval if its conditions change very slowly during that interval.

---

## 2.5 Channel Correlation Function

### Definition

A channel correlation function describes the statistical similarity between channel values at different times, frequencies, or spatial positions.

It helps determine how quickly the wireless channel changes.

### Time Autocorrelation

For a channel process h(t), its autocorrelation can be written as:

```text
R_h(Δt) = E[h(t)h*(t + Δt)]
```

Where:
- E = Expected value.
- h* = Complex conjugate.
- Δt = Time difference.

Interpretation:

- High correlation: Channel conditions are similar.
- Low correlation: Channel conditions have changed significantly.

### Why Channel Correlation Is Important

It is useful for:
- Estimating channel variation.
- Designing channel estimation techniques.
- Determining coherence time.
- Designing adaptive modulation.
- Designing diversity systems.

---

## 2.6 Large-Scale Path Loss

### Definition

Path loss is the reduction in signal power as a radio signal travels from transmitter to receiver.

Large-scale path loss describes the average signal attenuation over relatively large distances.

### Causes

- Distance between transmitter and receiver.
- Frequency of operation.
- Obstacles.
- Terrain.
- Building structures.
- Environmental conditions.

### Free-Space Path Loss (FSPL)

Free-space path loss describes signal attenuation when electromagnetic waves travel through an ideal unobstructed free-space environment.

Formula:

```text
FSPL(dB) = 20log10(4πd/λ)
```

Where:
- d = Distance.
- λ = Wavelength.

Since:

```text
λ = c/f
```

The formula can also be written as:

```text
FSPL(dB) = 20log10(4πdf/c)
```

For distance in kilometres and frequency in MHz:

```text
FSPL(dB) = 32.44 + 20log10(d_km) + 20log10(f_MHz)
```

### Example

Calculate free-space path loss for:
- Distance = 1 km.
- Frequency = 900 MHz.

```text
FSPL = 32.44 + 20log10(1) + 20log10(900)

     = 32.44 + 0 + 59.08

     = 91.52 dB
```

Therefore:

```text
FSPL ≈ 91.52 dB
```

### Important Observations

- Path loss increases as distance increases.
- Path loss increases as frequency increases when distance is fixed.
- Higher path loss means less received signal power.

---

## 2.7 Log-Distance Path Loss Model

The log-distance path loss model estimates signal attenuation over distance in practical environments.

Formula:

```text
PL(d) = PL(d0) + 10n log10(d/d0)
```

Where:
- PL(d) = Path loss at distance d.
- PL(d0) = Path loss at reference distance d0.
- n = Path loss exponent.
- d = Distance.
- d0 = Reference distance.

Typical approximate path-loss exponents:

| Environment | Approximate n |
|---|---:|
| Free space | 2 |
| Urban area | 2.7–3.5 |
| Indoor environment | 1.6–3.5 |
| Obstructed environment | Can be greater than 3 |

These are illustrative ranges, not universal constants.

---

## 2.8 Shadowing

### Definition

Shadowing is the variation in received signal strength caused by large obstacles between the transmitter and receiver.

Examples:
- Buildings.
- Hills.
- Trees.
- Large structures.

Shadowing can cause the received signal to become weaker even when the distance between transmitter and receiver remains nearly unchanged.

### Log-Normal Shadowing Model

```text
PL(d) = PL(d0) + 10nlog10(d/d0) + Xσ
```

Where:
- Xσ = Gaussian random variable in dB.
- σ = Standard deviation of shadowing.

The model is called log-normal because received signal power follows a log-normal distribution under the usual model assumptions.

### Path Loss vs Shadowing

| Path Loss | Shadowing |
|---|---|
| Average signal power reduction with distance | Signal variation due to obstacles |
| Mainly related to distance and propagation environment | Related to blockage and large objects |
| Usually modeled as a mean attenuation | Usually modeled as a random variation |
| Present in all practical propagation environments | Varies with location |

---

## 2.9 Small-Scale Multipath Fading Models

Two important statistical fading models are:

1. Rayleigh fading.
2. Rician fading.

### A. Rayleigh Fading

Rayleigh fading is used when there is no dominant direct line-of-sight component between transmitter and receiver.

The received signal consists of multiple reflected and scattered components.

Characteristics:
- No dominant direct signal.
- Multiple reflected paths.
- Received amplitude follows a Rayleigh distribution under the standard model.
- Commonly used to model certain non-line-of-sight environments.

Rayleigh probability density function:

```text
f_R(r) = (r/σ²) exp(-r²/(2σ²)), r >= 0
```

Where:
- r = Received signal envelope.
- σ = Scale parameter.

### B. Rician Fading

Rician fading occurs when a dominant line-of-sight component exists along with multiple scattered components.

Characteristics:
- Direct path is present.
- Reflected paths are also present.
- Often models environments with a strong dominant signal.
- Described using the Rician K-factor.

Rician K-factor:

```text
K = Power of dominant component
    ----------------------------
    Power of scattered components
```

### Rayleigh vs Rician Fading

| Rayleigh Fading | Rician Fading |
|---|---|
| No dominant LOS component | Dominant LOS component exists |
| All major received components are scattered | Direct and scattered components exist |
| Common in obstructed environments | Common in environments with a strong direct path |
| No dominant component parameter | Uses Rician K-factor |
| Can experience deep fades | Strong LOS component can reduce deep fading |

### Important Questions — Unit 2

1. Define multipath propagation and explain its causes.
2. Explain reflection, diffraction, and scattering.
3. Define small-scale fading and explain its types.
4. Differentiate between flat and frequency-selective fading.
5. Differentiate between slow and fast fading.
6. Explain the LTI and LTV wireless channel models.
7. Explain the channel correlation function.
8. Define path loss and derive the free-space path loss formula.
9. Explain the log-distance path loss model.
10. Differentiate between path loss and shadowing.
11. Explain Rayleigh and Rician fading.
12. Differentiate between Rayleigh and Rician fading.

---

# UNIT 3: WIRELESS COMMUNICATION TECHNIQUES

## 3.1 Bandpass Transmission

### Definition

Bandpass transmission is a communication technique in which information is transmitted using a carrier signal whose frequency lies within a particular frequency band.

The original information signal is used to modify a high-frequency carrier through modulation.

### Why Bandpass Transmission Is Required

- Enables wireless transmission using antennas.
- Allows different services to use different frequency bands.
- Supports frequency allocation.
- Enables long-distance radio communication.
- Allows multiple users to share the radio spectrum.

### Basic Modulation Process

```text
Information Signal
       |
       v
+------------------+
| Modulator        |
|                  | <---- Carrier Signal
+--------+---------+
         |
         v
 Modulated Signal
         |
         v
 Wireless Channel
         |
         v
+------------------+
| Demodulator      |
+--------+---------+
         |
         v
Recovered Signal
```

---

## 3.2 Signal Space Representation

### Definition

Signal space representation is a mathematical method of representing communication signals as points or vectors in a multidimensional coordinate system.

It helps analyze modulation and detection.

Each signal is represented using basis functions.

For example, a signal can be represented as:

```text
s(t) = s1φ1(t) + s2φ2(t) + ... + snφn(t)
```

Where:
- s(t) = Signal.
- φi(t) = Orthogonal basis functions.
- si = Signal coefficients.

### Signal Constellation Diagram

A constellation diagram represents digital modulation symbols in a coordinate plane.

For two-dimensional modulation:

- Horizontal axis: In-phase component (I).
- Vertical axis: Quadrature component (Q).

```text
             Q
             |
       Q3    |    Q2
             |
-------------+------------ I
             |
       Q4    |    Q1
             |
```

Each point represents a possible transmitted symbol.

### Decision Region

A decision region is the area around a constellation point in which a received signal is classified as that symbol.

The receiver chooses the most likely transmitted symbol based on the received signal.

### Importance

- Helps visualize modulation.
- Helps explain noise effects.
- Supports probability-of-error analysis.
- Helps compare modulation schemes.

---

## 3.3 Digital Modulation

### Definition

Digital modulation is the process of changing one or more characteristics of a carrier signal according to digital information.

The carrier's:
- Amplitude.
- Frequency.
- Phase.

can be changed to represent binary data.

### Main Types of Digital Modulation

1. Amplitude Shift Keying (ASK).
2. Frequency Shift Keying (FSK).
3. Phase Shift Keying (PSK).
4. Quadrature Amplitude Modulation (QAM).

### A. Amplitude Shift Keying (ASK)

ASK changes the amplitude of the carrier according to digital data.

Example:

```text
Bit 1 -> High amplitude
Bit 0 -> Low or zero amplitude
```

Advantages:
- Simple implementation.
- Simple transmitter design.

Disadvantages:
- Sensitive to amplitude noise.
- Less robust in fading environments.

### B. Frequency Shift Keying (FSK)

FSK changes the carrier frequency according to digital data.

Example:

```text
Bit 1 -> Frequency f1
Bit 0 -> Frequency f2
```

Advantages:
- Better amplitude-noise tolerance than basic ASK.
- Can use constant-envelope signaling in suitable forms.

Disadvantages:
- May require more bandwidth.
- Receiver design can be more complex.

### C. Phase Shift Keying (PSK)

PSK changes the phase of the carrier according to digital data.

Examples:
- BPSK.
- QPSK.
- 8-PSK.

Advantages:
- Good power efficiency in many configurations.
- Suitable for wireless communication.
- Used in many digital communication systems.

Disadvantages:
- Requires accurate phase synchronization.
- Performance can be affected by phase noise.

### D. Quadrature Amplitude Modulation (QAM)

QAM changes both amplitude and phase to represent digital symbols.

Examples:
- 16-QAM.
- 64-QAM.
- 256-QAM.

Higher-order QAM can transmit more bits per symbol but generally requires better signal quality.

### Digital Modulation Comparison

| Modulation | Changed Parameter | Main Characteristic |
|---|---|---|
| ASK | Amplitude | Simple but amplitude-sensitive |
| FSK | Frequency | Uses different frequencies |
| PSK | Phase | Uses different carrier phases |
| QAM | Amplitude and phase | High spectral efficiency |

---

## 3.4 Binary Phase Shift Keying (BPSK)

### Definition

BPSK is a digital modulation technique in which two different carrier phases represent binary 0 and 1.

The two phases are separated by 180 degrees.

Example:

```text
Binary 0 -> 0°
Binary 1 -> 180°
```

### Mathematical Representation

A simplified BPSK signal can be represented as:

```text
s(t) = √(2Eb/Tb) cos(2πfct + θ)
```

Where:
- Eb = Energy per bit.
- Tb = Bit duration.
- fc = Carrier frequency.
- θ = Phase (0 or π).

### BPSK Constellation

```text
       Q
       |
-------+---------------- I
       |
   *   |   *
 -1    |  +1
       |
```

### Advantages

- Simple modulation.
- Good noise performance.
- High power efficiency.

### Disadvantages

- Transmits one bit per symbol.
- Lower spectral efficiency than higher-order modulation schemes.

---

## 3.5 Quadrature Phase Shift Keying (QPSK)

### Definition

QPSK is a digital modulation technique that uses four different carrier phases to represent four possible symbols.

Each symbol represents two bits.

```text
Number of symbols = 4

Bits per symbol = log2(4) = 2
```

### Constellation Diagram

```text
                 Q
                 |
        01       |       00
          *      |      *
                 |
-----------------+---------------- I
                 |
          *      |      *
        11       |       10
                 |
```

The exact bit-to-phase mapping depends on the chosen implementation.

### Advantages

- Transmits two bits per symbol.
- Better spectral efficiency than BPSK.
- Widely used in digital communication.

### Disadvantages

- Requires phase synchronization.
- More complex than BPSK.
- Performance depends on signal quality and implementation.

### BPSK vs QPSK

| BPSK | QPSK |
|---|---|
| Two symbols | Four symbols |
| One bit per symbol | Two bits per symbol |
| 180-degree phase separation | Four phase states |
| Simpler constellation | More complex constellation |
| Lower bits per symbol | Higher bits per symbol |

---

## 3.6 Power Spectral Density (PSD)

### Definition

Power Spectral Density describes how the average power of a signal is distributed over frequency.

It shows which frequencies contain signal power and how much power is present in each frequency range.

Unit:
- Watts per Hertz (W/Hz).

### Importance of PSD

- Determines bandwidth usage.
- Helps analyze interference.
- Helps design filters.
- Supports spectrum allocation.
- Helps compare modulation techniques.

### Example

A signal may concentrate most of its power around a carrier frequency.

The PSD describes the frequency distribution of that power.

### PSD and Bandwidth

A wider spectrum means the signal occupies a larger frequency range.

A narrower spectrum can improve spectral efficiency, but practical filtering and data-rate requirements must also be considered.

---

## 3.7 Probability of Transmission Error

### Definition

Probability of error is the probability that a receiver incorrectly detects a transmitted bit or symbol.

Two common measures are:

**Bit Error Rate (BER)**

```text
BER = Number of incorrectly received bits
      -----------------------------------
          Total received bits
```

**Symbol Error Rate (SER)**

```text
SER = Number of incorrectly received symbols
      ---------------------------------------
          Total received symbols
```

### Factors Affecting Error Probability

- Signal-to-noise ratio.
- Modulation technique.
- Channel fading.
- Interference.
- Coding.
- Receiver design.
- Synchronization quality.

### Signal-to-Noise Ratio (SNR)

SNR compares signal power with noise power.

```text
SNR = Signal Power / Noise Power
```

In decibels:

```text
SNR(dB) = 10log10(Signal Power / Noise Power)
```

Higher SNR generally results in lower error probability for a fixed communication system.

### BPSK BER in an AWGN Channel

For coherent BPSK in an additive white Gaussian noise channel:

```text
BER = Q(√(2Eb/N0))
```

Where:
- Q(.) = Gaussian Q-function.
- Eb = Energy per bit.
- N0 = Noise power spectral density.

This formula assumes ideal coherent detection and an AWGN channel.

---

## 3.8 Receiver Techniques for Fading Dispersive Channels

### Introduction

A wireless receiver must recover the transmitted information even when the received signal is affected by fading, noise, interference, and multipath propagation.

A fading dispersive channel may introduce:
- Amplitude variation.
- Phase variation.
- Delay spread.
- Inter-symbol interference.

The receiver uses different techniques to reduce these effects.

Major techniques:
1. Diversity.
2. Equalization.
3. Channel estimation.
4. Error-control coding.

---

## 3.9 Channel Impairment Mitigation

Channel impairment mitigation means reducing the negative effects introduced by a wireless channel.

### Common Techniques

| Technique | Purpose |
|---|---|
| Diversity | Reduces fading effects |
| Equalization | Reduces inter-symbol interference |
| Channel coding | Detects or corrects errors |
| Adaptive modulation | Changes modulation according to channel quality |
| Power control | Adjusts transmission power |
| Interleaving | Distributes burst errors |
| Filtering | Reduces unwanted frequency components |

---

## 3.10 Diversity Techniques

### Definition

Diversity is a communication technique in which multiple independently or weakly correlated versions of the same information are received or transmitted to reduce the effect of fading.

The basic idea is that all signal copies are less likely to experience deep fading at exactly the same time if their channels are sufficiently independent.

### Need for Diversity

Wireless signals can become weak because of multipath fading.

If only one signal path is used, communication may fail during deep fading.

Diversity provides multiple signal paths, increasing the chance that at least one copy is received reliably.

### Types of Diversity

**1. Space Diversity**

Uses multiple antennas separated in space.

```text
             Antenna 1
                |
                v
Transmitter -----------------> Receiver 1

             Antenna 2
                |
                v
Transmitter -----------------> Receiver 2
```

**2. Frequency Diversity**

The same information is transmitted over different frequencies.

If one frequency experiences severe fading, another may remain usable.

**3. Time Diversity**

The same information is transmitted at different times.

Useful when channel conditions change over time.

**4. Polarization Diversity**

Uses antennas with different polarization orientations.

**5. Path Diversity**

Uses multiple propagation paths or network paths to improve reliability.

### Diversity Combining Methods

**A. Selection Combining (SC)**

The receiver selects the branch with the strongest received signal or best quality.

Advantages:
- Simple.
- Low complexity.

Disadvantages:
- Does not combine all available signal energy.

**B. Equal Gain Combining (EGC)**

All received branches are phase-aligned and combined with equal weights.

Advantages:
- Uses all branches.
- Simpler than optimal maximum-ratio combining.

Disadvantages:
- Does not account for different branch signal strengths optimally.

**C. Maximum Ratio Combining (MRC)**

MRC combines all received branches using weights based on their channel quality.

It gives stronger branches more influence.

Advantages:
- Provides excellent performance among common linear diversity combining methods under standard assumptions.
- Uses all available branches.

Disadvantages:
- More complex.
- Requires channel estimation and weighting.

### Comparison

| Selection Combining | Equal Gain Combining | Maximum Ratio Combining |
|---|---|---|
| Selects strongest branch | Combines all branches equally after phase correction | Combines all branches with optimized weights |
| Low complexity | Medium complexity | Higher complexity |
| Does not use every branch | Uses every branch | Uses every branch |
| Simple receiver | Moderate receiver | More advanced receiver |

---

## 3.11 Channel Equalization

### Definition

Channel equalization is a signal-processing technique used at the receiver to reduce distortion caused by the wireless channel, especially inter-symbol interference.

### Why Equalization Is Required

Multipath propagation causes delayed copies of transmitted symbols to arrive at different times.

These delayed copies may overlap with later symbols.

This produces Inter-Symbol Interference (ISI).

### Inter-Symbol Interference

ISI occurs when one transmitted symbol interferes with the detection of another symbol.

Example:

```text
Transmitted symbols:

| Symbol 1 | Symbol 2 | Symbol 3 |

Received symbols:

| Symbol 1 + delayed part of 1 |
            | Symbol 2 + delayed part of 2 |
```

### Basic Equalizer Architecture

```text
Received Signal
       |
       v
+---------------+
| Equalizer     |
+-------+-------+
        |
        v
Estimated Symbols
        |
        v
Decision Device
        |
        v
Recovered Data
```

### Types of Equalization

**1. Linear Equalizer**

Uses a linear filter to compensate for channel distortion.

Advantages:
- Relatively simple.
- Easy to implement.

Disadvantages:
- May amplify noise in some conditions.
- May not perform well for severe channel conditions.

**2. Zero Forcing (ZF) Equalizer**

Attempts to cancel inter-symbol interference by inverting the channel response.

For a simple frequency-domain channel:

```text
W(f) = 1/H(f)
```

Where:
- H(f) = Channel frequency response.
- W(f) = Equalizer response.

Limitation:
If H(f) is very small at a frequency, inversion may greatly amplify noise.

**3. Decision Feedback Equalizer (DFE)**

Uses previously detected symbols to estimate and cancel post-cursor inter-symbol interference.

Basic architecture:

```text
Received Signal
       |
       v
Feedforward Filter
       |
       +----------------------+
       |                      |
       v                      |
 Decision Device              |
       |                      |
       v                      |
Detected Symbols              |
       |                      |
       v                      |
Feedback Filter --------------+
       |
       v
ISI Cancellation
```

Advantages:
- Can reduce ISI effectively.
- Avoids some noise enhancement associated with linear zero-forcing equalization.

Disadvantages:
- Incorrect decisions may propagate.
- More complex than simple linear equalization.

### Diversity vs Equalization

| Diversity | Equalization |
|---|---|
| Reduces fading effects | Reduces channel distortion and ISI |
| Uses multiple signal copies or branches | Processes received signal |
| Improves reliability | Improves symbol detection |
| May use multiple antennas or frequencies | Uses filters and signal-processing algorithms |

---

## 3.12 Multiple Access Techniques

### Definition

Multiple access is a technique that allows multiple users to share the available communication resources of a wireless network.

The resources may include:
- Frequency.
- Time.
- Code.
- Space.

### Why Multiple Access Is Needed

- Many users share limited spectrum.
- Each user needs communication resources.
- Interference must be controlled.
- Network capacity must be improved.

### A. Frequency Division Multiple Access (FDMA)

FDMA divides the available frequency spectrum into separate frequency channels.

Each user receives a different frequency band.

```text
Frequency
   |
   | +----------+ User 1
   | +----------+ User 2
   | +----------+ User 3
   | +----------+ User 4
   +------------------------> Time
```

Advantages:
- Simple concept.
- Users can transmit simultaneously on different frequencies.

Disadvantages:
- Guard bands waste some spectrum.
- Fixed allocation may be inefficient when traffic varies.

### B. Time Division Multiple Access (TDMA)

TDMA divides communication time into time slots.

Users share the same frequency but transmit in different time slots.

```text
Time ----->

| User 1 | User 2 | User 3 | User 1 | User 2 |
```

Advantages:
- Efficient sharing of a frequency channel.
- Multiple users can use the same frequency at different times.

Disadvantages:
- Requires synchronization.
- Guard time may be required.
- Delay may occur while waiting for a slot.

### C. Code Division Multiple Access (CDMA)

CDMA allows multiple users to share the same frequency band at the same time using different spreading codes.

Each user's data is spread using a unique code.

```text
User 1 Data ---> Code 1 --\
User 2 Data ---> Code 2 ----> Shared Channel
User 3 Data ---> Code 3 --/       |
                                   v
                            Code-based receiver
```

Advantages:
- Supports multiple simultaneous users.
- Provides some resistance to narrowband interference.
- Can support soft handoff in certain cellular systems.

Disadvantages:
- Requires code management.
- Near-far problem can occur.
- Interference increases with the number of users.

### D. Space Division Multiple Access (SDMA)

SDMA separates users according to their spatial positions or beam directions.

It uses directional antennas or beamforming to serve different users in different spatial regions.

Advantages:
- Can improve capacity.
- Can reuse the same time and frequency resources spatially.

Disadvantages:
- Requires advanced antenna systems.
- Beam management can be complex.

### E. Orthogonal Frequency Division Multiple Access (OFDMA)

OFDMA divides the available spectrum into multiple orthogonal subcarriers and allocates groups of subcarriers to different users.

It is used in modern broadband wireless systems.

Advantages:
- Efficient resource allocation.
- Good handling of frequency-selective channels.
- Supports flexible scheduling.

Disadvantages:
- Requires synchronization.
- Sensitive to frequency offset and phase noise.
- High peak-to-average power ratio can be an issue.

### Multiple Access Comparison

| Technique | Resource Separation |
|---|---|
| FDMA | Frequency |
| TDMA | Time |
| CDMA | Code |
| SDMA | Space |
| OFDMA | Orthogonal subcarriers |

### Conflict-Free Multiple Access

Conflict-free access methods allocate resources so that users do not transmit in a way that creates collisions within the same assigned resource.

Examples:
- FDMA.
- TDMA.
- Scheduled OFDMA.

Random access methods, such as contention-based access, may experience collisions.

### Random Access vs Conflict-Free Access

| Random Access | Conflict-Free Access |
|---|---|
| Users compete for channel access | Resources are assigned or scheduled |
| Collisions may occur | Collisions are avoided within the assigned schedule |
| Can be efficient for bursty traffic | Can be efficient for predictable or scheduled traffic |
| Example: ALOHA, CSMA/CA | Example: TDMA, scheduled FDMA, scheduled OFDMA |

---

## 3.13 Spectral Efficiency

### Definition

Spectral efficiency measures how efficiently a communication system uses its available bandwidth to transmit information.

Formula:

```text
Spectral Efficiency = Data Rate / Bandwidth
```

Unit:

```text
bits/second/Hz (bps/Hz)
```

Example:

A system transmits 10 Mbps using 5 MHz bandwidth.

```text
Spectral Efficiency = 10 Mbps / 5 MHz

                    = 2 bps/Hz
```

### Factors Affecting Spectral Efficiency

- Modulation technique.
- Coding rate.
- Multiple access technique.
- Interference.
- SNR.
- Antenna configuration.
- Scheduling.

### Important Questions — Unit 3

1. Explain bandpass transmission.
2. Explain signal-space representation and decision regions.
3. Explain ASK, FSK, PSK, and QAM.
4. Explain BPSK and QPSK with constellation diagrams.
5. Define power spectral density and explain its importance.
6. Define BER and SNR.
7. Explain channel impairment mitigation techniques.
8. Explain diversity and its types.
9. Explain selection, equal-gain, and maximum-ratio combining.
10. Define channel equalization and explain its types.
11. Explain FDMA, TDMA, CDMA, SDMA, and OFDMA.
12. Differentiate between random access and conflict-free access.
13. Define spectral efficiency and solve numerical problems.

---

# UNIT 4: FUNDAMENTALS OF CELLULAR COMMUNICATION

## 4.1 Introduction to Cellular Communication

### Definition

Cellular communication is a mobile communication system in which a geographical area is divided into smaller regions called cells.

Each cell is served by a base station that provides wireless connectivity to mobile users within its coverage area.

### Basic Cellular Architecture

```text
             +----------------+
             | Mobile Device  |
             +-------+--------+
                     |
                     v
             +----------------+
             | Base Station   |
             | (Cell Site)    |
             +-------+--------+
                     |
                     v
             +----------------+
             | Backhaul /     |
             | Transport      |
             +-------+--------+
                     |
                     v
             +----------------+
             | Core Network   |
             +-------+--------+
                     |
                     v
             +----------------+
             | Internet /     |
             | Other Networks |
             +----------------+
```

### Main Components

**1. Mobile Station**

A mobile device used by a subscriber.

Examples:
- Smartphone.
- Cellular modem.
- IoT device.

**2. Base Station**

Provides radio connectivity to mobile devices within a cell.

**3. Base Station Controller or Radio Network Control Functions**

In some cellular architectures, control functions manage radio resources, handover, and base station coordination.

Modern cellular architectures distribute these functions differently.

**4. Core Network**

Provides services such as:
- Authentication.
- Mobility management.
- Session management.
- Routing.
- Internet connectivity.
- Subscriber management.

---

## 4.2 Cell Concept

### Definition

A cell is a geographical area served by a particular base station or sector of a base station.

A cellular network divides a large region into multiple cells to provide coverage and capacity.

### Why Cells Are Used

- To cover large geographical areas.
- To support mobile users.
- To reuse available frequencies.
- To improve capacity.
- To reduce transmission distance.
- To manage radio resources efficiently.

### Hexagonal Cell Model

Hexagons are commonly used in theoretical cellular network diagrams because they approximate a plane without gaps or overlaps.

```text
       ______       ______
      /      \     /      \
     /  Cell  \___/  Cell  \
     \        /   \        /
      \______/     \______/

       ______       ______
      /      \     /      \
     /  Cell  \___/  Cell  \
     \        /   \        /
      \______/     \______/
```

**Note:** Real-world radio coverage is not perfectly hexagonal.

---

## 4.3 Frequency Reuse

### Definition

Frequency reuse is the technique of using the same frequency channels in different cells that are sufficiently separated to reduce co-channel interference.

### Need for Frequency Reuse

The available radio spectrum is limited.

Assigning a unique frequency to every cell would waste spectrum and restrict network capacity.

Frequency reuse allows the same frequency to be used again in geographically separated cells.

### Frequency Reuse Pattern

```text
A  B  C  A  B  C

B  C  A  B  C  A

C  A  B  C  A  B
```

Cells marked with the same letter use the same frequency group in this simplified pattern.

### Cluster

A cluster is a group of adjacent cells in which each cell uses a different frequency allocation.

The frequency allocation pattern is repeated in other clusters.

### Cluster Size

For an ideal hexagonal cellular layout:

```text
N = i² + ij + j²
```

Where:
- N = Cluster size.
- i and j = Non-negative integers defining the reuse pattern.

Common cluster sizes include:

```text
N = 1, 3, 4, 7, 9, 12, 13, ...
```

### Frequency Reuse Ratio

The reuse ratio is:

```text
Q = D/R
```

Where:
- D = Distance between nearest co-channel cell centres.
- R = Cell radius.

For an ideal hexagonal layout:

```text
Q = √(3N)
```

Therefore:

```text
D/R = √(3N)
```

### Example

If cluster size N = 7:

```text
Q = √(3 × 7)

  = √21

  ≈ 4.58
```

Therefore, the co-channel reuse distance is approximately 4.58 times the cell radius under the ideal hexagonal model.

### Advantages

- Improves spectrum utilization.
- Increases system capacity.
- Allows many users to communicate.
- Supports large geographical coverage.

### Disadvantages

- Co-channel interference can occur.
- Requires careful frequency planning.
- Network optimization is necessary.

---

## 4.4 Spectrum Refarming

### Definition

Spectrum refarming is the process of reallocating an existing frequency band from one radio technology or service to another.

Example:

An operator may migrate a frequency band previously used by an older cellular technology to a newer technology, subject to regulatory permission and technical requirements.

### Need for Spectrum Refarming

- Older technologies may have declining usage.
- New technologies require additional capacity.
- Spectrum is limited.
- Efficient utilization is important.

### Challenges

- Existing users must be migrated.
- Devices must support the new technology.
- Regulatory approval may be required.
- Interference must be managed.
- Network equipment may need upgrades.

### Frequency Reuse vs Spectrum Refarming

| Frequency Reuse | Spectrum Refarming |
|---|---|
| Reuses the same frequencies in different cells | Changes the use or technology assigned to a frequency band |
| Improves spatial spectrum utilization | Improves spectrum utilization across technologies |
| Used in cellular frequency planning | Used during technology migration or spectrum reallocation |

---

## 4.5 Cell Cluster Concept

### Definition

A cell cluster is a group of neighboring cells in which each cell is assigned a different set of frequency channels.

After the cluster, the same frequency allocation pattern is repeated.

### Importance

- Helps plan frequency allocation.
- Controls co-channel interference.
- Determines frequency reuse distance.
- Helps estimate cellular network capacity.

### Relationship

```text
N = i² + ij + j²
```

```text
D/R = √(3N)
```

A larger cluster size generally increases the reuse distance but reduces the number of cells sharing the total spectrum in one cluster.

---

## 4.6 Co-Channel Interference

### Definition

Co-channel interference occurs when signals from different cells using the same frequency interfere with each other.

It is mainly associated with frequency reuse.

### Example

```text
Cell A (Frequency f1)
        |
        |  Interference
        |
Cell B (Frequency f1)
```

If two cells use the same frequency and are not sufficiently separated, their signals may interfere.

### Effects

- Reduced signal quality.
- Increased bit error rate.
- Reduced data throughput.
- Dropped calls.
- Poor network performance.

### Reduction Techniques

- Increase reuse distance.
- Improve frequency planning.
- Use sector antennas.
- Apply power control.
- Use interference coordination.
- Use advanced beamforming.

---

## 4.7 Adjacent-Channel Interference

### Definition

Adjacent-channel interference occurs when signals from nearby frequency channels interfere with the desired channel.

It may occur because of imperfect filtering, transmitter leakage, receiver limitations, or poor channel planning.

### Example

```text
Frequency Spectrum:

| Channel 1 | Channel 2 | Channel 3 |
                 ^
                 |
           Desired Channel

Energy leakage from nearby channels
may affect the desired channel.
```

### Reduction Techniques

- Use guard bands where appropriate.
- Improve transmitter filtering.
- Improve receiver selectivity.
- Use proper channel allocation.
- Control transmission power.

### Co-Channel vs Adjacent-Channel Interference

| Co-Channel Interference | Adjacent-Channel Interference |
|---|---|
| Same frequency is reused | Nearby frequency channels interfere |
| Related to frequency reuse | Related to imperfect channel separation |
| Controlled by reuse distance and coordination | Controlled by filtering and channel spacing |
| Can occur between distant cells | Can occur between neighboring channels |

---

## 4.8 Call Blocking and Call Delay

### Call Blocking

Call blocking occurs when a new call request cannot be accepted because the required network resources are unavailable.

Example:

A cell has no free traffic channel available when a user attempts to make a call.

### Call Delay

Call delay is the time a user waits before a call is successfully established.

Delay may occur because:
- Resources are temporarily unavailable.
- The network is processing requests.
- The system queues call requests.
- Signaling takes time.

### Call Blocking vs Call Delay

| Call Blocking | Call Delay |
|---|---|
| Call request is rejected | Call setup is postponed |
| No available resource or policy restriction | Resource may become available later |
| User may need to retry | User waits for connection |
| Measured using blocking probability | Measured using waiting time |

### Grade of Service (GoS)

Grade of Service describes the quality of service provided by a telecommunication system, often in terms of blocking probability and delay.

---

## 4.9 Channel Allocation Strategies

Channel allocation is the process of assigning available communication channels to cells or users.

### A. Fixed Channel Allocation (FCA)

Each cell receives a fixed set of channels.

Advantages:
- Simple implementation.
- Easy planning.
- Low allocation complexity.

Disadvantages:
- Inefficient when traffic varies.
- Some cells may have unused channels while others are congested.

### B. Dynamic Channel Allocation (DCA)

Channels are assigned dynamically according to current demand and availability.

Advantages:
- Better adaptation to changing traffic.
- Can improve resource utilization.

Disadvantages:
- More complex.
- Requires additional control and coordination.

### C. Hybrid Channel Allocation (HCA)

Combines fixed and dynamic allocation.

Some channels are permanently assigned, while others are dynamically allocated.

### Comparison

| FCA | DCA | HCA |
|---|---|---|
| Fixed channel assignment | Dynamic assignment | Combination |
| Simple | Complex | Moderate to complex |
| Less adaptive | More adaptive | Balanced |
| May waste idle channels | Better adapts to demand | Uses fixed and flexible resources |

### Important Questions — Unit 4

1. Define cellular communication and explain its architecture.
2. Explain the concept of cells and clusters.
3. Define frequency reuse and explain its importance.
4. Derive the frequency reuse ratio.
5. Solve numerical problems on cluster size and reuse distance.
6. Explain spectrum refarming.
7. Differentiate between co-channel and adjacent-channel interference.
8. Explain call blocking and call delay.
9. Explain fixed, dynamic, and hybrid channel allocation.
10. Explain the methods used to reduce cellular interference.

---

# UNIT 5: MOBILITY MANAGEMENT

## 5.1 Introduction to Mobility Management

### Definition

Mobility management refers to the techniques used by a wireless network to maintain communication and track the location of mobile devices as they move from one location or cell to another.

It allows users to move while remaining connected to network services.

### Need for Mobility Management

- Users move between cells.
- Devices change access points.
- Calls and data sessions should continue.
- Networks must locate mobile devices.
- Resources must be allocated to moving users.

### Main Functions

1. Call Admission Control.
2. Handoff Management.
3. Location Management.
4. Traffic Management.

---

## 5.2 Call Admission Control (CAC)

### Definition

Call Admission Control is a network mechanism that decides whether a new call or connection request should be accepted based on available network resources and quality-of-service requirements.

### Purpose

- Prevent network overload.
- Maintain existing connection quality.
- Control congestion.
- Ensure resource availability.
- Maintain QoS.

### Basic Working

```text
New Connection Request
          |
          v
+----------------------+
| Check Available      |
| Network Resources    |
+----------+-----------+
           |
           v
     Is capacity
      available?
       /     \
     Yes      No
      |        |
      v        v
   Accept    Reject or
   Request   Delay Request
      |
      v
 Allocate Resources
```

### Factors Considered

- Available channels.
- Bandwidth.
- Network load.
- User priority.
- Required data rate.
- Delay requirements.
- Current QoS.

### Advantages

- Prevents overload.
- Protects existing sessions.
- Improves resource utilization.
- Maintains service quality.

### Disadvantages

- New users may be rejected.
- Requires resource estimation.
- Complex policies may be needed.

---

## 5.3 Handoff Management

### Definition

Handoff (also called handover) is the process of transferring an active communication session from one cell, base station, or access point to another without unnecessarily interrupting the communication.

### Example

A user is travelling in a vehicle while talking on a mobile phone.

As the user moves away from the current cell and enters another cell, the network transfers the connection to the new cell.

### Handoff Diagram

```text
        Cell A                       Cell B
   +-------------+              +-------------+
   |             |              |             |
   |     BS1     |              |     BS2     |
   |      |      |              |      |      |
   +------|------+              +------|------+
          |                            |
          |        Mobile User         |
          |              |
          +--------------+------------>
                    Moving
```

### Basic Handoff Process

1. Mobile device communicates with the serving cell.
2. Network monitors signal strength and quality.
3. The mobile device or network identifies a need for handoff.
4. The target cell is selected.
5. Resources are reserved or allocated.
6. The connection is transferred.
7. The old connection is released when appropriate.

### Types of Handoff

**1. Hard Handoff**

In hard handoff, the old connection is released before or as the new connection is established.

It is commonly described as:

```text
Break Before Make
```

**2. Soft Handoff**

In soft handoff, the mobile device may maintain connections with more than one base station during the transition.

It is commonly described as:

```text
Make Before Break
```

**3. Horizontal Handoff**

A handoff between access points or cells using the same type of network technology.

Example:
- Wi-Fi AP to another Wi-Fi AP.
- LTE cell to another LTE cell.

**4. Vertical Handoff**

A handoff between different types of network technologies.

Example:
- Wi-Fi to cellular.
- Cellular to Wi-Fi.

### Hard vs Soft Handoff

| Hard Handoff | Soft Handoff |
|---|---|
| Break before make | Make before break |
| Old link is released during transition | Multiple links may temporarily coexist |
| Common in many cellular handover procedures | Used in certain CDMA systems |
| May cause a brief interruption | Can provide smoother transition |
| Simpler resource relationship | May require additional resources |

### Handoff vs Roaming

| Handoff | Roaming |
|---|---|
| Transfers an active connection between cells or access points | Allows a subscriber to use a different network or service area |
| Focuses on connection continuity | Focuses on service availability across network areas |
| Usually occurs during movement | May involve a different operator or administrative domain |

---

## 5.4 Handoff Strategies

A handoff strategy determines when and how a network transfers a mobile connection.

Common criteria include:
- Received signal strength.
- Signal-to-interference-plus-noise ratio.
- User speed.
- Cell load.
- Available resources.
- QoS requirements.

### Signal Strength-Based Handoff

A mobile device may be transferred when the signal from a neighboring cell becomes sufficiently stronger than the serving cell.

### Hysteresis

Hysteresis introduces a difference threshold to avoid unnecessary repeated handoffs.

Without hysteresis, a device near a cell boundary may frequently switch between two cells.

### Handoff Delay

The time required to complete a handoff.

A long handoff delay may cause:
- Voice interruption.
- Packet loss.
- Increased latency.
- Session degradation.

---

## 5.5 Location Management

### Definition

Location management is the process of maintaining information about the approximate current location of mobile devices so that incoming calls and data can be routed to them.

### Two Main Operations

1. Location Update.
2. Paging.

### A. Location Update

When a mobile device moves into a new location area, it may inform the network of its new location.

The network updates its location records.

### B. Paging

Paging is the process of searching for a mobile device in a known location area when the network needs to deliver an incoming call or service request.

### Location Management Diagram

```text
        Mobile Device
              |
              v
       Location Update
              |
              v
       +--------------+
       | Location     |
       | Database     |
       +--------------+
              |
              v
       Incoming Call
              |
              v
            Paging
              |
              v
       Mobile Device Found
```

### Location Update vs Paging

| Location Update | Paging |
|---|---|
| Device reports its location | Network searches for the device |
| Usually initiated by mobility or network rules | Usually initiated by an incoming service request |
| Updates location records | Helps deliver incoming calls or data |
| May consume signaling resources | May consume radio resources |

---

## 5.6 Location Management in Cellular Networks

Cellular networks divide geographical areas into cells and location areas.

A location area contains multiple cells.

The network tracks the approximate location of a mobile device rather than necessarily tracking its exact physical coordinates continuously.

### Main Concepts

**1. Cell**

The smallest geographical radio coverage unit in a simplified cellular model.

**2. Location Area**

A group of cells used for location tracking.

**3. Location Register / Subscriber Database**

Stores subscriber and location-related information.

In GSM architecture, important databases include:
- HLR: Home Location Register.
- VLR: Visitor Location Register.

### HLR

The Home Location Register stores permanent subscriber-related information and current location information needed for service delivery.

### VLR

The Visitor Location Register stores temporary information about subscribers currently being served by a particular network area.

### Simplified Architecture

```text
       Mobile Device
              |
              v
         Base Station
              |
              v
          MSC / VLR
              |
              v
             HLR
              |
              v
       Other Network
```

This is a simplified conceptual representation of a GSM-style network.

---

## 5.7 Location Management in PCS Networks

PCS stands for Personal Communications Services.

PCS is a broad term for systems and services designed to provide personal wireless communication.

Location management in PCS networks enables users to access communication services while moving between service areas.

Important functions:
- Registration.
- Location update.
- Paging.
- Authentication.
- Roaming support.
- Handoff.

### Cellular vs PCS Location Management

| Cellular Network | PCS Network |
|---|---|
| Traditionally associated with cellular mobile systems | Broader personal communication service concept |
| Uses cells and location areas | Can integrate multiple personal communication services |
| Tracks mobile subscribers | Tracks users across supported service areas |
| Supports mobility and paging | Supports mobility and service continuity |

---

## 5.8 Traffic Calculation

Traffic calculation is used to estimate the communication load generated by users in a network.

It helps determine:
- Number of channels.
- Network capacity.
- Blocking probability.
- Resource requirements.

### Traffic Intensity

Traffic intensity is measured in Erlangs.

One Erlang represents one communication channel being occupied continuously for one hour during a one-hour observation period.

Formula:

```text
A = λ × H
```

Where:
- A = Traffic intensity in Erlangs.
- λ = Average call arrival rate (calls per unit time).
- H = Average holding time in the same time unit.

### Example 1

Suppose:
- 60 calls arrive in one hour.
- Average call duration = 3 minutes.

Convert holding time into hours:

```text
H = 3/60 = 0.05 hour
```

Traffic:

```text
A = 60 × 0.05

  = 3 Erlangs
```

Therefore, the traffic intensity is 3 Erlangs.

### Example 2

Suppose a network receives 120 calls per hour, and the average holding time is 2 minutes.

```text
H = 2/60 hour

A = 120 × 2/60

A = 4 Erlangs
```

### Busy Hour Traffic

Busy Hour Traffic (BHT) is the traffic generated during the busiest one-hour period.

It is important for capacity planning because networks must be designed to handle high-demand periods.

### Erlang B Formula

Erlang B estimates the probability that a call is blocked in a system with a fixed number of channels and no waiting queue under the model's assumptions.

```text
B(C,A) = (A^C / C!) /
         Σ(A^k / k!), k = 0 to C
```

Where:
- A = Offered traffic in Erlangs.
- C = Number of channels.
- B(C,A) = Blocking probability.

### Erlang B Assumptions

- Calls arrive randomly.
- Call duration follows an exponential distribution.
- There is no waiting queue.
- Blocked calls are cleared rather than queued.

### Important Questions — Unit 5

1. Define mobility management and explain its functions.
2. Explain Call Admission Control.
3. Define handoff and explain its working process.
4. Differentiate between hard and soft handoff.
5. Differentiate between horizontal and vertical handoff.
6. Explain handoff strategies.
7. Define location management and explain location update and paging.
8. Explain location management in cellular networks.
9. Explain HLR and VLR.
10. Explain location management in PCS networks.
11. Define traffic intensity and solve Erlang problems.
12. Explain Erlang B and its purpose.

---

# UNIT 6: OVERVIEW OF MOBILE NETWORK AND TRANSPORT LAYER

## 6.1 Introduction

A mobile network allows devices to communicate while moving between different locations.

The network layer is responsible for logical addressing and packet delivery.

The transport layer provides end-to-end communication services between applications.

Important topics in this unit include:
- Mobile IP.
- IPv6.
- Session Initiation Protocol.
- Wireless Application Protocol.
- Mobile routing protocols.
- TCP improvements for wireless networks.

---

## 6.2 Internet Protocol (IP)

### Definition

Internet Protocol is a network-layer protocol responsible for addressing and forwarding packets between networks.

IP provides logical addressing so that devices can communicate across interconnected networks.

### Main Functions

- Logical addressing.
- Packet forwarding.
- Routing support.
- Fragmentation behavior depending on IP version.
- Inter-network communication.

### IP Packet Delivery

```text
Source Device
      |
      v
+-------------+
| IP Packet   |
+-------------+
      |
      v
Router
      |
      v
Router
      |
      v
Destination Device
```

### IP Address

An IP address identifies a network interface logically within an IP network.

Two major versions:
- IPv4.
- IPv6.

---

## 6.3 Mobile IP

### Definition

Mobile IP is a network-layer mobility mechanism that allows a mobile node to move between networks while maintaining a stable home address for communication.

Traditional IP routing depends on network location. If a device moves to a different network, its point of attachment changes.

Mobile IP provides a mechanism to maintain reachability while the device is away from its home network.

### Important Terms

**1. Mobile Node (MN)**

A device that changes its network attachment point while maintaining communication.

**2. Home Network**

The network associated with the mobile node's permanent home address.

**3. Home Address**

The permanent IP address associated with the mobile node.

**4. Foreign Network**

A network currently visited by the mobile node.

**5. Care-of Address (CoA)**

An address representing the mobile node's current point of attachment in a visited network.

**6. Home Agent (HA)**

A router or mobility agent in the home network that maintains information about the mobile node's current location.

**7. Foreign Agent (FA)**

In Mobile IPv4, a router in the visited network that can assist the mobile node with mobility functions.

Mobile IPv6 does not use a foreign agent in the same way.

### Mobile IP Architecture

```text
          Correspondent Node
                  |
                  v
             Internet
                  |
                  v
             Home Agent
                  |
             Tunneling
                  |
                  v
          Foreign Network
                  |
                  v
             Mobile Node
```

### How Mobile IP Works

1. A mobile node has a permanent home address.
2. It moves to a foreign network.
3. It obtains or discovers a Care-of Address.
4. It registers its current location with the Home Agent.
5. The Home Agent maintains the mapping between the home address and Care-of Address.
6. Packets addressed to the home address can be intercepted and forwarded toward the current location.
7. The mobile node receives packets while away from the home network.

### Advantages

- Supports mobility.
- Maintains a stable home address.
- Allows continued reachability.
- Separates device identity from its current network attachment point.

### Limitations

- Additional signaling overhead.
- Tunneling overhead.
- Potential routing inefficiency.
- Security and registration concerns.
- Handover delay.

---

## 6.4 Agent Discovery

### Definition

Agent discovery is the process through which a mobile node identifies mobility agents and determines whether it is connected to its home network or a foreign network.

In Mobile IPv4, agent discovery can use agent advertisements and agent solicitations.

### Agent Advertisement

A mobility agent periodically sends an advertisement indicating its presence and capabilities.

### Agent Solicitation

A mobile node sends a request to discover an available mobility agent when it needs one.

### Purpose

- Discover available agents.
- Identify network attachment.
- Obtain mobility-related information.
- Support registration and movement detection.

---

## 6.5 Tunneling and Encapsulation

### Tunneling

Tunneling is a technique in which one packet is carried inside another packet to transport it through an intermediate network.

### Encapsulation

Encapsulation means adding an outer header around an existing packet.

In Mobile IP, a packet addressed to the mobile node's home address may be encapsulated and forwarded toward its Care-of Address.

### Tunneling Diagram

```text
Original IP Packet:

+----------------------+----------------+
| Original IP Header   | Original Data  |
+----------------------+----------------+

After Encapsulation:

+----------------------+----------------------+----------------+
| Outer IP Header      | Original IP Header   | Original Data  |
+----------------------+----------------------+----------------+
```

### Tunneling Process

1. A packet arrives at the Home Agent.
2. The Home Agent identifies the mobile node's current Care-of Address.
3. It encapsulates the original packet.
4. The encapsulated packet is forwarded through the network.
5. The receiving endpoint decapsulates it.
6. The original packet is delivered to the mobile node.

### Advantages

- Supports packet delivery to mobile nodes.
- Allows forwarding across different networks.
- Maintains the original packet's addressing information.

### Disadvantages

- Additional header overhead.
- Increased packet size.
- May introduce extra delay.
- Requires mobility-related processing.

---

## 6.6 IPv6 — Internet Protocol Version 6

### Definition

IPv6 is the newer version of the Internet Protocol designed to provide a much larger address space and improve several aspects of IP networking.

### Need for IPv6

IPv4 uses 32-bit addresses.

IPv6 uses 128-bit addresses.

IPv4 address space is limited compared with the number of connected devices and network interfaces.

IPv6 provides a vastly larger address space.

### IPv4 vs IPv6

| IPv4 | IPv6 |
|---|---|
| 32-bit address | 128-bit address |
| Dotted decimal notation | Hexadecimal colon-separated notation |
| Example: 192.168.1.1 | Example: 2001:db8::1 |
| Smaller address space | Vastly larger address space |
| Broadcast supported | No broadcast; uses multicast and anycast |
| Router fragmentation may occur | Routers do not fragment packets |
| Header has variable length | Base header has fixed 40-byte length |

### IPv6 Address Example

```text
2001:0db8:0000:0000:0000:ff00:0042:8329
```

It can be compressed:

```text
2001:db8::ff00:42:8329
```

### IPv6 Address Compression

Two rules are commonly used:

**Rule 1: Leading zeros in each hexadecimal block may be omitted.**

Example:

```text
0db8 -> db8
0042 -> 42
```

**Rule 2: One consecutive sequence of all-zero blocks may be replaced by ::**

Example:

```text
2001:0db8:0000:0000:0000:0000:0000:0001

2001:db8::1
```

The double-colon compression can be used only once in an address because otherwise the number of omitted blocks would be ambiguous.

### IPv6 Header

Main fields:

| Field | Function |
|---|---|
| Version | Identifies IP version |
| Traffic Class | Traffic priority and handling |
| Flow Label | Identifies packets belonging to a flow |
| Payload Length | Length of payload after base header |
| Next Header | Identifies the next header or upper-layer protocol |
| Hop Limit | Limits packet forwarding lifetime |
| Source Address | Sender's IPv6 address |
| Destination Address | Receiver's IPv6 address |

### IPv6 Advantages

- Very large address space.
- Simplified base header.
- Better support for autoconfiguration.
- Improved multicast support.
- No broadcast.
- Extension headers for optional functionality.
- Supports modern IP networking.

---

## 6.7 Session Initiation Protocol (SIP)

### Definition

Session Initiation Protocol is an application-layer signaling protocol used to establish, modify, and terminate communication sessions.

It is commonly used in:
- Voice over IP (VoIP).
- Video calls.
- Multimedia communication.
- Internet telephony.

SIP does not itself carry the actual voice or video media in the usual architecture. Media is commonly carried using RTP or related protocols.

### Main SIP Functions

- Session establishment.
- Session modification.
- Session termination.
- User location.
- Registration.
- Invitation and response handling.

### SIP Components

**1. User Agent (UA)**

An endpoint that initiates or receives SIP communication.

**2. User Agent Client (UAC)**

The part of a user agent that sends SIP requests.

**3. User Agent Server (UAS)**

The part of a user agent that receives and responds to SIP requests.

**4. Proxy Server**

Forwards SIP requests and responses toward the destination.

**5. Registrar Server**

Accepts registration requests from user agents.

**6. Location Server**

Stores information about the current location or contact address of registered users.

### SIP Architecture

```text
+-------------+             +-------------+
| User Agent A|             | User Agent B|
+------+------+             +------+------+
       |                           ^
       | SIP Request               |
       v                           |
+-------------+                    |
| SIP Proxy   | -------------------+
| / Registrar|
+-------------+
```

This is a simplified logical architecture.

### Basic SIP Call Flow

```text
Caller                  Callee
  |                        |
  |------ INVITE ---------->|
  |<----- 100 Trying -------|
  |<----- 180 Ringing ------|
  |<----- 200 OK -----------|
  |------ ACK ------------->|
  |                        |
  |<==== RTP Media ========>|
  |                        |
  |------ BYE ------------->|
  |<----- 200 OK -----------|
```

### Common SIP Methods

| Method | Purpose |
|---|---|
| INVITE | Initiates a session |
| ACK | Confirms final response to INVITE |
| BYE | Terminates a session |
| CANCEL | Cancels a pending request |
| REGISTER | Registers a user |
| OPTIONS | Queries capabilities |

### SIP and Mobility

SIP can support communication with users whose network attachment or contact address changes.

Registration and location services help route session requests to the user's current contact address.

### Advantages

- Supports multimedia sessions.
- Flexible and extensible.
- Supports user mobility through registration and location mechanisms.
- Can work with different media protocols.

### Limitations

- Requires signaling infrastructure.
- Security must be configured carefully.
- NAT traversal may require additional mechanisms.
- Session signaling and media delivery are separate concerns.

---

## 6.8 Wireless Application Protocol (WAP)

### Definition

Wireless Application Protocol is a set of protocols and standards historically designed to enable internet-like services on mobile devices with limited processing power, memory, and network bandwidth.

WAP was especially important in early mobile internet systems.

### Need for WAP

Early mobile devices had:
- Small screens.
- Limited memory.
- Limited processing capability.
- Slow wireless connections.
- Limited browser functionality.

WAP provided a framework for delivering suitable content to such devices.

### WAP Architecture

Traditional WAP architecture includes:

1. Wireless Application Environment (WAE).
2. Wireless Session Protocol (WSP).
3. Wireless Transaction Protocol (WTP).
4. Wireless Transport Layer Security (WTLS).
5. Wireless Datagram Protocol (WDP).

### Simplified Architecture

```text
+------------------------------+
| Wireless Application        |
| Environment (WAE)            |
+------------------------------+
| Wireless Session Protocol   |
+------------------------------+
| Wireless Transaction        |
| Protocol                    |
+------------------------------+
| Wireless Transport Layer    |
| Security                    |
+------------------------------+
| Wireless Datagram Protocol  |
+------------------------------+
| Bearer Network               |
+------------------------------+
```

### WAP Gateway

A WAP gateway historically acted as an intermediary between a mobile device and internet services.

It could perform protocol conversion and content adaptation.

### Advantages

- Designed for early mobile devices.
- Supported mobile internet services.
- Considered limited device capabilities.
- Provided a structured protocol stack.

### Limitations

- Limited compared with modern mobile browsers.
- Required gateway infrastructure.
- Less relevant with modern smartphones and broadband mobile internet.

---

## 6.9 Mobile Ad Hoc Networks (MANETs)

### Definition

A Mobile Ad Hoc Network is a wireless network formed by mobile devices without requiring fixed infrastructure or a centralized access point.

Each device can act as both:
- A host.
- A router.

### Characteristics

- Infrastructure-less.
- Self-organizing.
- Dynamic topology.
- Wireless communication.
- Multi-hop routing.
- Distributed operation.

### MANET Architecture

```text
        Node A
        /   \
       /     \
   Node B --- Node C
      |         |
      |         |
   Node D --- Node E
```

If Node A cannot directly reach Node E, packets may travel through intermediate nodes.

### Applications

- Disaster recovery.
- Military communication.
- Temporary events.
- Emergency response.
- Remote area communication.
- Vehicle ad hoc networks.

### Challenges

- Dynamic topology.
- Limited battery power.
- Routing overhead.
- Wireless interference.
- Security.
- Limited bandwidth.

---

## 6.10 Mobile Routing Protocols

Routing is the process of determining a path through which packets travel from source to destination.

MANET routing protocols must adapt to changing network topology.

Three important protocols:

1. DSDV.
2. AODV.
3. DSR.

---

## 6.11 Destination-Sequenced Distance Vector (DSDV)

### Definition

DSDV is a proactive, table-driven routing protocol designed for mobile ad hoc networks.

It is based on the Bellman-Ford distance-vector routing approach and uses destination sequence numbers to identify fresh routes and avoid routing loops.

### Main Features

- Proactive routing.
- Maintains routing tables.
- Uses destination sequence numbers.
- Periodically exchanges routing information.
- Routes are available before data transmission.

### Routing Table

A routing table may contain:

| Destination | Next Hop | Hop Count | Sequence Number |
|---|---|---:|---:|
| A | A | 0 | 10 |
| B | B | 1 | 12 |
| C | B | 2 | 14 |
| D | C | 3 | 18 |

The values are illustrative.

### Working of DSDV

1. Each node maintains a routing table.
2. Nodes periodically broadcast routing updates.
3. Neighboring nodes receive updates.
4. Routing information is updated based on sequence number and route metric.
5. The freshest valid route is preferred.
6. The routing table changes when topology changes.

### Sequence Number

A destination sequence number helps determine the freshness of routing information.

A route with a newer sequence number is generally preferred over one with an older sequence number.

When sequence numbers are equal, a route with a smaller metric, such as hop count, may be preferred.

### Advantages

- Routes are available before sending data.
- Destination sequence numbers help prevent routing loops.
- Route lookup is simple.

### Disadvantages

- Periodic updates consume bandwidth.
- Routing overhead can be high.
- Not efficient for very dynamic or large networks in all situations.
- Maintains routes that may not be used.

---

## 6.12 Ad Hoc On-Demand Distance Vector (AODV)

### Definition

AODV is a reactive routing protocol for mobile ad hoc networks.

It discovers routes only when a source node needs to send data to a destination.

### Main Features

- On-demand routing.
- Uses route discovery.
- Uses route maintenance.
- Uses destination sequence numbers.
- Maintains routing tables.

### Main Control Messages

**1. RREQ — Route Request**

Sent by a source node to discover a route to a destination.

**2. RREP — Route Reply**

Sent by a destination or an intermediate node with a sufficiently fresh route.

**3. RERR — Route Error**

Used to report broken or invalid routes.

**4. HELLO Messages**

May be used to detect neighbor connectivity.

### Route Discovery

Suppose Node A wants to communicate with Node D.

```text
A ---- B ---- C ---- D
```

Step 1: A broadcasts RREQ.

Step 2: Neighboring nodes forward the request if appropriate.

Step 3: D receives the request.

Step 4: D sends RREP back toward A.

Step 5: A establishes a route.

Step 6: Data transmission begins.

### Route Discovery Diagram

```text
Source A                         Destination D
   |                                    |
   |------------ RREQ ----------------->|
   |                                    |
   |<----------- RREP ------------------|
   |                                    |
   |========== Data Packets ===========>|
```

The diagram simplifies the actual multi-hop process.

### Advantages

- Routes are discovered only when required.
- Reduces unnecessary periodic routing updates.
- Uses sequence numbers for route freshness.
- Supports changing network topology.

### Disadvantages

- Route discovery introduces initial delay.
- Flooding RREQ messages may cause overhead.
- Broken routes require maintenance.

---

## 6.13 Dynamic Source Routing (DSR)

### Definition

DSR is a reactive routing protocol for MANETs in which the complete route to the destination is included in the packet header.

It uses two main mechanisms:
1. Route Discovery.
2. Route Maintenance.

### Main Features

- On-demand routing.
- Source routing.
- Route cache.
- Route discovery.
- Route maintenance.

### Route Discovery

When a source does not know a route:
1. It broadcasts a Route Request.
2. Intermediate nodes append their identifiers.
3. The request reaches the destination.
4. The destination returns a Route Reply containing the discovered route.

### Route Maintenance

If a link breaks:
- A Route Error may be generated.
- The source can use another cached route.
- If no valid route exists, a new discovery process may begin.

### Advantages

- No need for periodic routing advertisements in the same manner as proactive protocols.
- Can use cached routes.
- Supports multiple routes in some situations.

### Disadvantages

- Packet headers can become large.
- Route caches may contain stale routes.
- Source routing overhead increases with path length.

---

## 6.14 DSDV vs AODV vs DSR

| Feature | DSDV | AODV | DSR |
|---|---|---|---|
| Routing type | Proactive | Reactive | Reactive |
| Route discovery | Maintains routes in advance | On demand | On demand |
| Routing information | Routing tables | Routing tables | Source routes |
| Main mechanism | Sequence numbers and periodic updates | RREQ, RREP, RERR | Route discovery and route maintenance |
| Packet header | Does not carry complete source route | Does not normally carry complete source route | Carries source route |
| Initial route delay | Usually low | Route discovery delay | Route discovery delay |
| Control overhead | Periodic update overhead | Discovery and maintenance overhead | Discovery and maintenance overhead |
| Suitable situation | When routes should be available immediately | When traffic is intermittent | When source routing and route caching are useful |

### Important Exam Question: Explain DSDV

DSDV is a proactive routing protocol used in mobile ad hoc networks. It maintains a routing table at every node. Each entry contains destination information, next hop, hop count, and destination sequence number. Nodes exchange routing updates periodically or when significant topology changes occur. Sequence numbers help identify fresh routes and prevent routing loops. DSDV provides routes before data transmission but creates additional routing overhead due to periodic updates.

### Important Exam Question: Explain AODV

AODV is a reactive routing protocol that discovers routes only when required. A source broadcasts a Route Request (RREQ). The destination or an intermediate node with a sufficiently fresh route replies using Route Reply (RREP). When a link breaks, Route Error (RERR) messages are used to report the failure. AODV reduces unnecessary periodic routing updates but introduces route discovery delay.

---

## 6.15 Transmission Control Protocol (TCP)

### Definition

TCP is a connection-oriented transport-layer protocol that provides reliable, ordered, and error-checked delivery of data between applications.

### Main Features

- Connection-oriented communication.
- Reliable delivery.
- Ordered byte stream.
- Error detection.
- Retransmission.
- Flow control.
- Congestion control.

### TCP Three-Way Handshake

```text
Client                         Server
  |                               |
  |---------- SYN --------------->|
  |<--------- SYN + ACK ----------|
  |---------- ACK --------------->|
  |                               |
  |       Connection Established  |
```

### TCP Reliability

TCP uses:
- Sequence numbers.
- Acknowledgements.
- Checksums.
- Retransmissions.
- Timers.

### Why TCP Faces Problems in Wireless Networks

Traditional TCP interprets packet loss as a possible sign of network congestion.

However, wireless packet loss may also occur because of:
- Fading.
- Interference.
- Handover.
- Temporary disconnection.
- Wireless link errors.

If TCP treats every loss as congestion, it may unnecessarily reduce its transmission rate.

---

## 6.16 TCP Improvements for Wireless Networks

### A. Mobile TCP

Mobile TCP refers to approaches that adapt TCP behavior to mobile environments.

One approach is to use a supervisory mechanism between the fixed network and mobile device to avoid unnecessary connection failure during temporary disconnection.

The exact architecture depends on the particular Mobile TCP proposal.

### B. Indirect TCP (I-TCP)

I-TCP splits a TCP connection into two parts:

1. Fixed host to base station.
2. Base station to mobile host.

```text
Fixed Host
    |
    | Standard TCP
    |
Base Station
    |
    | Wireless TCP
    |
Mobile Host
```

Advantages:
- Wireless losses can be handled separately.
- Fixed-network TCP performance may be protected.

Disadvantages:
- Breaks end-to-end TCP semantics.
- Requires state at the base station.
- Handover must transfer connection state.

### C. Snooping TCP

Snooping TCP uses a mechanism at the base station to monitor TCP packets and acknowledgements.

It may locally retransmit lost wireless packets without requiring the sender to perform an end-to-end retransmission immediately.

Advantages:
- Preserves the end-to-end connection.
- Can improve performance over lossy wireless links.

Disadvantages:
- Requires monitoring at the base station.
- Encryption may limit visibility into transport-layer information.
- Handover and caching complexity may arise.

### D. Timeout Freezing

Timeout freezing is a technique in which TCP retransmission timers are temporarily suspended or adjusted when a mobile device is expected to be disconnected.

Purpose:
- Avoid unnecessary retransmission.
- Avoid premature connection failure.
- Resume communication after connectivity returns.

### E. Selective Retransmission

Selective retransmission sends only the missing or corrupted data segments rather than retransmitting all previously transmitted data.

Selective Acknowledgement (SACK) is an important TCP mechanism that helps the sender identify which data ranges have arrived successfully.

Advantages:
- Reduces unnecessary retransmission.
- Improves efficiency.
- Useful when only some packets are lost.

### Comparison of TCP Improvements

| Technique | Main Idea |
|---|---|
| I-TCP | Splits connection at the base station |
| Snooping TCP | Locally monitors and retransmits wireless losses |
| Timeout Freezing | Suspends or adjusts timers during disconnection |
| Selective Retransmission | Retransmits missing data selectively |
| Mobile TCP | Adapts TCP behavior to mobile communication conditions |

### Important Questions — Unit 6

1. Define Mobile IP and explain its architecture.
2. Explain Mobile IP packet delivery.
3. Explain agent discovery.
4. Define tunneling and encapsulation with diagrams.
5. Explain IPv6 and its advantages.
6. Compare IPv4 and IPv6.
7. Explain IPv6 address compression.
8. Explain the IPv6 packet header.
9. Define SIP and explain its architecture.
10. Explain the SIP call establishment process.
11. Explain WAP and its protocol architecture.
12. Define MANET and explain its characteristics.
13. Explain DSDV, AODV, and DSR.
14. Compare DSDV, AODV, and DSR.
15. Explain TCP and its major features.
16. Why does traditional TCP face problems in wireless networks?
17. Explain I-TCP, Snooping TCP, timeout freezing, and selective retransmission.

---

# UNIT 7: ADVANCES IN WIRELESS NETWORKING

## 7.1 Introduction

Wireless networking continues to evolve to support:
- Higher data rates.
- Lower latency.
- More connected devices.
- Better reliability.
- Improved spectrum utilization.
- Intelligent network management.

Modern wireless systems combine radio communication, advanced antennas, software-defined networking, virtualization, and IoT technologies.

---

## 7.2 4G Technology

### Definition

4G is the fourth generation of mobile communication technology designed to provide high-speed broadband services using advanced radio access and IP-based networking.

LTE and LTE-Advanced are major technologies associated with 4G.

### Main Features of 4G

1. High-speed mobile broadband.
2. IP-based network services.
3. Improved spectral efficiency.
4. Lower latency compared with earlier generations.
5. Better multimedia support.
6. Improved capacity.
7. Support for advanced mobility.

### 4G Architecture

```text
+-------------------+
| Mobile Device     |
+---------+---------+
          |
          v
+-------------------+
| LTE Radio Access  |
| Network (E-UTRAN) |
+---------+---------+
          |
          v
+-------------------+
| EPC Core Network  |
+---------+---------+
          |
          v
+-------------------+
| Internet /        |
| External Networks |
+-------------------+
```

### Major LTE Core Components

- MME: Mobility Management Entity.
- S-GW: Serving Gateway.
- P-GW: Packet Data Network Gateway.
- HSS: Home Subscriber Server.

### 4G Applications

- HD video streaming.
- Video calling.
- Online gaming.
- Mobile banking.
- Cloud applications.
- Mobile broadband.
- IoT connectivity.

### Challenges of 4G

- High deployment cost.
- Spectrum availability.
- Coverage in rural areas.
- Network congestion.
- Backhaul requirements.
- Interference management.
- Device compatibility.

---

## 7.3 Multicarrier Modulation

### Definition

Multicarrier modulation is a communication technique in which data is transmitted over multiple carrier frequencies instead of using only one carrier.

The available bandwidth is divided into multiple subcarriers.

### Need for Multicarrier Modulation

Wireless channels may experience frequency-selective fading.

Using multiple subcarriers can make the channel easier to handle because each subcarrier can occupy a relatively narrow bandwidth.

### OFDM

Orthogonal Frequency Division Multiplexing (OFDM) is a major multicarrier modulation technique.

It divides a high-rate data stream into multiple lower-rate streams transmitted simultaneously over orthogonal subcarriers.

### OFDM Architecture

```text
Input Data
    |
    v
Serial-to-Parallel
    |
    v
+-------------------+
| Subcarrier        |
| Modulation        |
+-------------------+
    |
    v
Inverse FFT (IFFT)
    |
    v
Parallel-to-Serial
    |
    v
Add Cyclic Prefix
    |
    v
Wireless Channel
```

At the receiver, the reverse operations are performed.

### Orthogonality

Subcarriers are designed so that their frequency spacing allows them to remain mathematically orthogonal over the useful symbol interval.

This reduces interference between ideal synchronized subcarriers.

### Cyclic Prefix

A cyclic prefix is a copy of the end portion of an OFDM symbol inserted at the beginning.

Purpose:
- Reduces the effects of multipath delay spread.
- Helps maintain orthogonality.
- Simplifies equalization when the channel delay spread is within the cyclic-prefix duration.

### Advantages of OFDM

- Handles frequency-selective fading effectively.
- Supports high data rates.
- Enables flexible resource allocation.
- Simplifies equalization.
- Supports efficient multicarrier transmission.

### Disadvantages

- High peak-to-average power ratio.
- Sensitive to frequency offset.
- Sensitive to synchronization errors.
- Requires relatively complex signal processing.

### Single Carrier vs Multicarrier

| Single Carrier | Multicarrier |
|---|---|
| Uses one main carrier | Uses multiple subcarriers |
| Equalization can be complex in dispersive channels | Can simplify equalization |
| Lower implementation complexity in some systems | Requires FFT/IFFT processing in OFDM |
| May be less flexible for frequency-selective channels | Can adapt resources across subcarriers |

---

## 7.4 Smart Antenna Techniques

### Definition

A smart antenna is an antenna system that uses signal processing and multiple antenna elements to improve communication performance by controlling or adapting the direction of transmission and reception.

### Main Features

- Directional signal transmission.
- Beamforming.
- Interference reduction.
- Spatial filtering.
- Improved coverage.
- Better signal quality.

### Types of Smart Antennas

**1. Switched Beam Antenna**

Uses a set of predefined directional beams.

The system selects the beam that provides the best signal quality.

**2. Adaptive Array Antenna**

Adjusts antenna weights dynamically based on signal conditions.

It can direct a beam toward a desired user and reduce interference from unwanted directions.

### Beamforming

Beamforming is a signal-processing technique that controls the phase and amplitude of signals from multiple antenna elements to create a desired radiation pattern.

### Simple Diagram

```text
          Antenna Array
       +------------------+
       |  A1  A2  A3  A4  |
       +------------------+
                |
                |
                v
           Directed Beam
                |
                v
             User
```

### Advantages

- Improves signal strength.
- Reduces interference.
- Improves spatial reuse.
- Can improve coverage and capacity.
- Supports multi-user communication.

### Limitations

- Requires multiple antenna elements.
- Requires signal processing.
- Increases system complexity.
- Requires accurate channel information.

---

## 7.5 Adaptive Modulation

### Definition

Adaptive modulation is a technique in which the modulation scheme is dynamically changed according to current channel conditions.

The network may select a higher-order modulation scheme when the channel is good and a more robust scheme when the channel is poor.

### Example

```text
Good Channel:
256-QAM or 64-QAM
        |
        v
Higher data rate

Poor Channel:
QPSK or BPSK
        |
        v
More robust transmission
```

The exact scheme depends on the system and channel conditions.

### Working

1. The receiver estimates channel quality.
2. Channel-quality information is reported to the transmitter.
3. The transmitter selects a suitable modulation and coding scheme.
4. Data is transmitted using the selected scheme.
5. The process repeats as channel conditions change.

### Advantages

- Improves throughput.
- Adapts to changing channel conditions.
- Improves resource utilization.
- Balances data rate and reliability.

### Disadvantages

- Requires channel estimation.
- Requires feedback.
- Rapid channel changes may make adaptation difficult.
- Feedback introduces overhead.

---

## 7.6 Cognitive Radio

### Definition

Cognitive Radio is an intelligent radio system that can observe its radio environment and adapt its transmission parameters to improve spectrum utilization while respecting regulatory and interference constraints.

### Main Functions

1. Spectrum sensing.
2. Spectrum management.
3. Spectrum sharing.
4. Spectrum mobility.

### Why Cognitive Radio Is Needed

Radio spectrum is limited.

However, some licensed spectrum bands may be underutilized at certain times or locations.

Cognitive radio aims to use available spectrum more efficiently without causing harmful interference to protected users.

### Cognitive Radio Architecture

```text
+----------------------+
| Radio Environment    |
+----------+-----------+
           |
           v
+----------------------+
| Spectrum Sensing     |
+----------+-----------+
           |
           v
+----------------------+
| Decision Engine      |
+----------+-----------+
           |
           v
+----------------------+
| Adaptive Radio       |
| Configuration        |
+----------+-----------+
           |
           v
       Transmission
```

### Spectrum Sensing

The radio observes the spectrum to identify available or occupied frequency bands.

### Spectrum Management

The radio selects suitable spectrum resources based on:
- Availability.
- Quality.
- Interference.
- Regulatory constraints.

### Spectrum Sharing

Multiple users or systems coordinate the use of available spectrum.

### Spectrum Mobility

A radio changes its operating frequency when required, such as when a licensed user needs access.

### Advantages

- Improves spectrum utilization.
- Adapts to changing radio environments.
- Can reduce unnecessary interference.
- Supports flexible wireless communication.

### Challenges

- Accurate spectrum sensing.
- Hidden-node problems.
- Security.
- Regulatory compliance.
- Coordination among users.

---

## 7.7 Introduction to 5G and Its Vision

### Definition

5G is the fifth generation of mobile communication technology designed to support enhanced mobile broadband, massive device connectivity, and highly reliable low-latency services.

### Vision of 5G

5G aims to connect:
- People.
- Machines.
- Vehicles.
- Sensors.
- Industrial systems.
- Smart infrastructure.

### Three Major Service Categories

**1. Enhanced Mobile Broadband (eMBB)**

Provides high data rates and improved broadband capacity.

Examples:
- 4K/8K streaming.
- AR/VR.
- High-speed mobile internet.

**2. Ultra-Reliable Low-Latency Communication (URLLC)**

Designed for applications that require high reliability and low latency.

Examples:
- Industrial automation.
- Remote control systems.
- Time-sensitive communication.

**3. Massive Machine-Type Communication (mMTC)**

Supports a very large number of connected devices.

Examples:
- Smart meters.
- Environmental sensors.
- Smart city devices.
- Agricultural sensors.

### Important 5G Technologies

- Massive MIMO.
- Beamforming.
- Millimeter-wave communication.
- Network slicing.
- Software-defined networking.
- Network function virtualization.
- Flexible radio access.

### 5G Challenges

- High deployment cost.
- Spectrum availability.
- Coverage challenges at higher frequencies.
- Dense infrastructure requirements.
- Security and privacy.
- Energy efficiency.
- Device compatibility.

### 4G vs 5G

| 4G | 5G |
|---|---|
| LTE and LTE-Advanced | 5G New Radio |
| Mobile broadband focus | Broadband, IoT, and low-latency service categories |
| Uses MIMO | Supports advanced massive MIMO |
| Limited network slicing support compared with 5G architecture | Supports network slicing in the 5G system |
| Earlier core architecture | Service-based 5G core architecture |

---

## 7.8 Wireless Network Virtualization

### Definition

Wireless network virtualization is the process of dividing or abstracting physical wireless network resources into multiple logical networks that can operate independently over shared infrastructure.

### Basic Concept

A single physical infrastructure can support multiple logical networks.

Example:

A mobile operator may use the same physical network infrastructure to provide:
- A high-throughput service.
- An IoT service.
- An enterprise service.
- A low-latency service.

### Architecture

```text
          Physical Infrastructure
     +-----------------------------+
     | Base Stations               |
     | Antennas                    |
     | Spectrum                    |
     | Servers                     |
     | Transport Network           |
     +--------------+--------------+
                    |
                    v
             Virtualization
                    |
       +------------+------------+
       |            |            |
       v            v            v
   Virtual       Virtual      Virtual
   Network 1    Network 2    Network 3
       |            |            |
       v            v            v
   Service A    Service B    Service C
```

### Main Components

- Physical infrastructure.
- Virtual network resources.
- Resource allocation.
- Isolation.
- Management and orchestration.

### Advantages

- Better resource utilization.
- Flexible service creation.
- Reduced infrastructure duplication.
- Improved scalability.
- Support for multiple service requirements.

### Challenges

- Resource isolation.
- Security.
- Performance guarantees.
- Dynamic resource allocation.
- Management complexity.

---

## 7.9 Wireless Sensor Network (WSN)

### Definition

A Wireless Sensor Network is a collection of spatially distributed sensor nodes that communicate wirelessly to monitor physical or environmental conditions.

### Examples

- Temperature monitoring.
- Air-quality monitoring.
- Agriculture monitoring.
- Forest-fire detection.
- Industrial monitoring.
- Smart buildings.

### Components of a Sensor Node

1. Sensor.
2. Microcontroller or processor.
3. Wireless transceiver.
4. Power source.
5. Optional storage.

### Sensor Node Architecture

```text
+---------------------+
| Sensor              |
+----------+----------+
           |
           v
+---------------------+
| Processor           |
+----------+----------+
           |
           v
+---------------------+
| Wireless            |
| Transceiver         |
+----------+----------+
           |
           v
       Sink / Gateway
           |
           v
       Server / App
```

### WSN Architecture

```text
 Sensor Node A ----\
 Sensor Node B -----\
 Sensor Node C ------> Gateway ----> Server
 Sensor Node D -----/
 Sensor Node E ----/
```

### Characteristics

- Distributed nodes.
- Wireless communication.
- Limited power.
- Limited memory.
- Limited processing capability.
- Often deployed in large numbers.
- May operate without constant human intervention.

### Advantages

- Easy deployment.
- Remote monitoring.
- Reduced cabling.
- Scalable sensing.
- Useful in inaccessible areas.

### Limitations

- Limited battery life.
- Wireless interference.
- Security issues.
- Limited bandwidth.
- Node failure.
- Environmental damage.

---

## 7.10 Radio Frequency Identification (RFID)

### Definition

RFID is an identification technology that uses radio waves to identify and track objects equipped with RFID tags.

### Main Components

1. RFID Tag.
2. RFID Reader.
3. Antenna.
4. Backend database or application.

### RFID Architecture

```text
+-------------+
| RFID Tag    |
+------+------+
       |
       | Radio Signal
       v
+-------------+
| RFID Reader |
+------+------+
       |
       v
+-------------+
| Backend     |
| Database    |
+-------------+
```

### Types of RFID Tags

**1. Passive RFID Tag**

- Does not have its own battery.
- Receives energy from the reader's radio field.
- Generally lower cost.
- Usually has a shorter read range than active tags.

**2. Active RFID Tag**

- Has its own power source.
- Can transmit signals using its powered radio system.
- Generally supports longer read ranges.
- More expensive and requires battery maintenance.

**3. Semi-Passive RFID Tag**

- Has a battery for internal circuitry.
- May rely on the reader's signal for communication.

### RFID Applications

- Inventory management.
- Access control.
- Supply chain tracking.
- Library management.
- Asset tracking.
- Contactless identification.

### Advantages

- Contactless identification.
- Fast reading.
- Can identify multiple tags depending on system design.
- Useful for automation.

### Disadvantages

- Privacy concerns.
- Tag collision.
- Metal and liquid can affect some RFID systems.
- Implementation cost.
- Read range limitations.

---

## 7.11 WSN vs RFID

| WSN | RFID |
|---|---|
| Collects environmental or physical measurements | Identifies and tracks tagged objects |
| Sensor nodes are the main components | Tags and readers are the main components |
| Can support multi-hop communication | Often uses reader-tag communication |
| Used for monitoring | Used for identification and tracking |
| Examples: temperature and air-quality monitoring | Examples: inventory and access control |

---

## 7.12 Li-Fi

### Definition

Li-Fi stands for Light Fidelity.

It is a wireless communication technology that uses light, generally visible light, to transmit data.

A light source can be modulated rapidly to encode information, and a photodetector receives the optical signal.

### Basic Working Principle

1. Data is supplied to an LED transmitter.
2. The LED changes its light intensity according to the encoded data.
3. The optical signal travels through the environment.
4. A photodetector receives the light.
5. The receiver converts it into an electrical signal.
6. The data is decoded.

### Li-Fi Architecture

```text
Data Source
     |
     v
+-------------+
| LED Driver  |
+------+------+
       |
       v
+-------------+
| LED Light   |
| Transmitter |
+------+------+
       |
       | Optical Signal
       v
+-------------+
| Photodetector|
+------+------+
       |
       v
+-------------+
| Receiver    |
| / Decoder   |
+------+------+
       |
       v
Recovered Data
```

### Advantages

- Uses optical spectrum.
- Does not create radio-frequency interference in the same way as RF systems.
- Can be useful in RF-sensitive environments.
- Can reuse lighting infrastructure in suitable designs.

### Disadvantages

- Light can be blocked by obstacles.
- Coverage may require suitable illumination or optical paths.
- Performance can be affected by ambient light.
- Uplink design is an additional challenge.
- It does not automatically replace Wi-Fi.

### Li-Fi vs Wi-Fi

| Li-Fi | Wi-Fi |
|---|---|
| Uses light for data transmission | Uses radio waves |
| Requires optical reception | Uses radio transceivers |
| Can be affected by physical light blockage | Can often penetrate some walls |
| Useful in selected optical communication environments | Widely used general wireless networking |
| Requires suitable light-based infrastructure | Uses wireless access points |

---

## 7.13 Software-Defined Wireless Networks

### Definition

Software-Defined Wireless Networking is an approach in which network control and management functions are made more programmable and separated from the underlying forwarding or radio infrastructure.

It applies software-defined networking ideas to wireless networks.

### Traditional Network

In traditional networks, control logic and forwarding functions may be closely integrated within network devices.

### SDN-Based Network

SDN separates:
- Control Plane.
- Data Plane.

### Control Plane

Responsible for making network decisions.

Examples:
- Routing decisions.
- Policy management.
- Resource control.
- Network configuration.

### Data Plane

Responsible for forwarding packets according to installed rules.

### SDN Architecture

```text
+--------------------------+
| Application Layer        |
| Network Applications     |
+------------+-------------+
             |
             v
+--------------------------+
| Control Plane            |
| SDN Controller           |
+------------+-------------+
             |
             v
+--------------------------+
| Data Plane               |
| Switches / Network Nodes |
+--------------------------+
             |
             v
       Network Traffic
```

### Advantages

- Centralized logical control.
- Programmable management.
- Flexible policy deployment.
- Easier network automation.
- Improved visibility.

### Challenges

- Controller availability.
- Security.
- Scalability.
- Controller-to-device communication overhead.
- Integration with existing wireless infrastructure.

### SDN vs Traditional Networking

| Traditional Networking | SDN |
|---|---|
| Control may be distributed in individual devices | Control can be logically centralized |
| Device-specific configuration | Programmable control |
| More manual management in many deployments | Supports automation |
| Less flexible for some dynamic policies | More flexible policy management |

**Important:** A logically centralized SDN controller does not necessarily mean a single physical controller. Production systems may use distributed and redundant controllers.

---

## 7.14 Open BTS

### Definition

OpenBTS stands for Open Base Transceiver Station.

It is an open-source software-based GSM access network implementation that allows compatible radio hardware and software to provide cellular access functionality.

It has been used for experimental, research, and private cellular network deployments.

### Basic Concept

Traditional GSM base stations use specialized telecommunications equipment.

OpenBTS uses software-based components and compatible radio hardware to implement cellular access functionality.

### Simplified Architecture

```text
Mobile Phone
     |
     | GSM Radio Interface
     v
+----------------------+
| Compatible Radio     |
| Hardware             |
+----------+-----------+
           |
           v
+----------------------+
| OpenBTS Software     |
+----------+-----------+
           |
           v
+----------------------+
| Back-end Services    |
| / IP Network         |
+----------------------+
```

### Applications

- Cellular networking research.
- Educational experiments.
- Private network research.
- Rural connectivity experimentation.
- Testing GSM-related concepts.

### Advantages

- Open-source implementation.
- Useful for learning cellular network concepts.
- Flexible experimental environment.
- Can reduce dependence on traditional proprietary base station software.

### Limitations

- Requires compatible radio hardware.
- Requires careful configuration.
- Regulatory authorization is essential.
- Security and operational limitations must be considered.
- Support and compatibility vary across versions and hardware.

---

## 7.15 Open Cellular Networks

### Definition

Open cellular networks refer to cellular network approaches that use open hardware, software, interfaces, or architectures to make cellular infrastructure more accessible, flexible, and interoperable.

The term can refer to different projects and architectures.

One example is OpenCellular, an initiative associated with open-source cellular infrastructure development.

### Main Goals

- Reduce deployment barriers.
- Support rural connectivity.
- Encourage open infrastructure.
- Improve interoperability.
- Support innovation.
- Reduce dependence on proprietary equipment.

### Potential Components

- Radio hardware.
- Base station software.
- Antenna systems.
- Backhaul.
- Core network.
- Network management software.

### Advantages

- More open development.
- Research opportunities.
- Flexible deployment.
- Potentially lower costs in suitable use cases.

### Challenges

- Regulatory requirements.
- Spectrum licensing.
- Network security.
- Hardware availability.
- Maintenance.
- Technical expertise.
- Integration with commercial networks.

### OpenBTS vs Open Cellular Networks

| OpenBTS | Open Cellular Networks |
|---|---|
| A specific open-source GSM access implementation | A broader concept of open cellular infrastructure |
| Focuses on software-based GSM access functionality | May include radio access, hardware, software, and network architecture |
| Used for experiments and deployments where supported | Used to develop more open and accessible cellular systems |
| Requires compatible radio hardware | Hardware and software requirements depend on the project |

### Important Questions — Unit 7

1. Explain 4G technology and its features.
2. Explain 4G architecture and applications.
3. Define multicarrier modulation and explain OFDM.
4. Explain cyclic prefix and its importance.
5. Differentiate between single-carrier and multicarrier modulation.
6. Define smart antennas and explain beamforming.
7. Explain adaptive modulation.
8. Define cognitive radio and explain its functions.
9. Explain 5G vision and its three major service categories.
10. Explain wireless network virtualization.
11. Define WSN and explain its architecture.
12. Explain RFID and its types.
13. Differentiate between WSN and RFID.
14. Explain Li-Fi and compare it with Wi-Fi.
15. Explain software-defined wireless networking.
16. Explain OpenBTS and its applications.
17. Explain open cellular networks.

---

# LABORATORY WORKS

The following practical notes cover the seven laboratory activities listed in the CSC331 syllabus.

The exact commands and software interfaces may differ depending on the selected tool version.

---

## LAB 1: DSSS, CHANNEL CODING AND LINE CODING

### Objective

To implement and understand:
1. Direct Sequence Spread Spectrum.
2. Channel coding.
3. Line coding.

### A. Line Coding

#### Definition

Line coding is the process of converting digital data into a digital signal suitable for transmission over a physical medium.

### Common Line Coding Techniques

**1. Unipolar NRZ**

- Binary 1 is represented by a positive voltage.
- Binary 0 is represented by zero voltage.

**2. Polar NRZ-L**

- Binary 1 and 0 are represented using opposite voltage levels.

**3. NRZ-I**

- A transition represents one binary value.
- No transition represents the other value, depending on the convention.

**4. Manchester Coding**

- Each bit period contains a transition in the middle.
- The direction of transition represents the bit value.

**5. Differential Manchester**

- There is always a middle transition.
- The presence or absence of a transition at the beginning represents the bit value.

### Comparison

| Encoding | Main Characteristic |
|---|---|
| Unipolar NRZ | Uses zero and positive levels |
| Polar NRZ | Uses positive and negative levels |
| NRZ-I | Uses transitions to represent data |
| Manchester | Mid-bit transition |
| Differential Manchester | Mid-bit transition and differential representation |

### B. Channel Coding

#### Definition

Channel coding adds controlled redundancy to transmitted information so that the receiver can detect or correct errors.

### Types

**1. Error Detection Coding**

Detects whether errors have occurred.

Examples:
- Parity bit.
- Checksum.
- CRC.

**2. Error Correction Coding**

Allows the receiver to correct certain errors.

Examples:
- Hamming code.
- Convolutional code.
- Reed-Solomon code.
- LDPC code.

### Simple Parity Example

Original data:

```text
1011
```

Number of ones = 3.

For even parity, add parity bit 1:

```text
10111
```

Now the total number of ones is 4, which is even.

### C. DSSS Implementation Concept

```text
Input Data
    |
    v
Spreading Code Generator
    |
    v
Spread Data
    |
    v
Channel with Noise
    |
    v
Despreading
    |
    v
Recovered Data
```

### Example Python Code: Basic DSSS Demonstration

```python
import numpy as np

# Original binary data
data = np.array([1, 0, 1, 1])

# Convert bits into bipolar representation
bipolar = 2 * data - 1

# Spreading code
code = np.array([1, -1, 1, -1])

# Spread each data bit
spread_signal = np.concatenate([
    bit * code for bit in bipolar
])

print("Original Data:", data)
print("Bipolar Data:", bipolar)
print("Spreading Code:", code)
print("Spread Signal:", spread_signal)

# Despreading
recovered = []

for i in range(0, len(spread_signal), len(code)):
    chip_group = spread_signal[i:i + len(code)]

    correlation = np.sum(chip_group * code)

    recovered.append(1 if correlation > 0 else 0)

print("Recovered Data:", recovered)
```

### Expected Output

```text
Original Data: [1 0 1 1]
Bipolar Data: [ 1 -1  1  1]
Spreading Code: [ 1 -1  1 -1]

Recovered Data: [1, 0, 1, 1]
```

### Result

DSSS spreads the original data using a spreading sequence. The receiver uses the same synchronized code to despread and recover the original information.

---

## LAB 2: ANALYZE WiMAX AND Wi-Fi PERFORMANCE

### Objective

To study and compare the performance of WiMAX and Wi-Fi using a network simulation tool such as NetSim or an equivalent environment.

### Important Performance Parameters

**1. Throughput**

The amount of successfully delivered data per unit time.

```text
Throughput = Successfully Delivered Data
             --------------------------
                    Time
```

**2. Latency**

The time required for data to travel from source to destination.

**3. Packet Delivery Ratio (PDR)**

```text
PDR = Packets Successfully Received
      -----------------------------
      Packets Sent
      × 100%
```

**4. Packet Loss Ratio**

```text
Packet Loss Ratio = Lost Packets
                    ------------
                    Sent Packets
                    × 100%
```

**5. Jitter**

Variation in packet delay.

It is important for real-time applications such as voice and video.

### Suggested Simulation Steps

1. Open the selected network simulator.
2. Create a wireless network scenario.
3. Add wireless nodes.
4. Configure the Wi-Fi or WiMAX technology.
5. Configure the transmission parameters.
6. Set traffic sources and destinations.
7. Run the simulation.
8. Record throughput, latency, packet loss, and PDR.
9. Repeat using the other technology.
10. Compare the results.

### Observation Table

| Parameter | Wi-Fi | WiMAX |
|---|---|---|
| Throughput | Record result | Record result |
| Latency | Record result | Record result |
| Packet Loss | Record result | Record result |
| PDR | Record result | Record result |
| Coverage | Record result | Record result |

Do not write invented simulation results. Fill this table using the actual simulator output.

### Result

The experiment helps compare wireless network technologies under selected simulation conditions.

The results depend on topology, traffic load, channel conditions, configuration, and simulator assumptions.

---

## LAB 3: QPSK DETECTOR AND BER VS SNR

### Objective

To implement a QPSK detector and study the relationship between Bit Error Rate and Signal-to-Noise Ratio.

### QPSK Recap

QPSK represents two bits per symbol using four possible phase states.

```text
Bits per symbol = log2(4) = 2
```

### QPSK Constellation

```text
             Q
             |
       01    |    00
          *  |  *
-------------+------------- I
          *  |  *
       11    |    10
             |
```

### BER

BER is the ratio of incorrectly detected bits to total transmitted bits.

```text
BER = Error Bits / Total Bits
```

### SNR

```text
SNR = Signal Power / Noise Power
```

### Relationship Between BER and SNR

Generally:

- Low SNR produces more errors.
- High SNR produces fewer errors.
- BER decreases as SNR increases for a fixed modulation and channel model.

### Python Simulation: QPSK over AWGN

```python
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(42)

number_of_bits = 200000

# Generate random bits
bits = np.random.randint(0, 2, number_of_bits)

# Ensure an even number of bits
bits = bits[:len(bits) // 2 * 2]

# Group into pairs
bit_pairs = bits.reshape(-1, 2)

# Gray-style QPSK mapping
I = 1 - 2 * bit_pairs[:, 0]
Q = 1 - 2 * bit_pairs[:, 1]

# Unit-energy QPSK symbols
symbols = (I + 1j * Q) / np.sqrt(2)

snr_db_values = np.arange(0, 13, 2)
ber_values = []

for snr_db in snr_db_values:

    snr_linear = 10 ** (snr_db / 10)

    # For unit average symbol energy, complex noise variance = 1/SNR
    noise_variance = 1 / snr_linear

    noise = np.sqrt(noise_variance / 2) * (
        np.random.randn(len(symbols)) +
        1j * np.random.randn(len(symbols))
    )

    received = symbols + noise

    # QPSK detection
    detected_i = (received.real < 0).astype(int)
    detected_q = (received.imag < 0).astype(int)

    detected_bits = np.column_stack(
        (detected_i, detected_q)
    ).reshape(-1)

    errors = np.sum(bits != detected_bits)

    ber = errors / len(bits)

    ber_values.append(ber)

    print(
        f"SNR = {snr_db} dB, "
        f"Errors = {errors}, BER = {ber}"
    )

plt.semilogy(snr_db_values, ber_values, marker="o")
plt.xlabel("SNR (dB)")
plt.ylabel("Bit Error Rate")
plt.title("QPSK BER vs SNR over AWGN")
plt.grid(True)
plt.show()
```

### Result

The simulation demonstrates that BER generally decreases as SNR increases in an AWGN channel.

---

## LAB 4: IMPLEMENT PULSE-SHAPING FILTERS

### Objective

To understand and implement pulse-shaping filters used in digital wireless communication.

### Definition

Pulse shaping is the process of designing transmitted signal pulses to control bandwidth and reduce inter-symbol interference.

### Why Pulse Shaping Is Required

- Controls occupied bandwidth.
- Reduces unwanted spectral components.
- Helps prevent ISI.
- Improves signal transmission characteristics.

### Nyquist Criterion

The Nyquist criterion for zero ISI requires that the overall pulse response be zero at all symbol sampling instants except the desired symbol instant.

For a symbol period T:

```text
p(0) = 1

p(kT) = 0, for non-zero integer k
```

### Raised Cosine Filter

A raised cosine filter is commonly used for pulse shaping.

Its frequency response has:
- A flat central region.
- A cosine-shaped roll-off region.
- Zero response outside its bandwidth.

### Roll-Off Factor

The roll-off factor is represented by α.

```text
0 <= α <= 1
```

- α = 0 gives ideal minimum bandwidth.
- Higher α increases bandwidth.
- Higher α provides a wider transition band.

### Raised Cosine Bandwidth

For symbol rate Rs:

```text
Bandwidth = (1 + α)Rs / 2
```

This is the one-sided baseband bandwidth convention for a raised-cosine spectrum.

### Root Raised Cosine

A Root Raised Cosine (RRC) filter is often used at the transmitter and receiver.

The combined response of matched transmit and receive RRC filters produces a raised-cosine response under ideal conditions.

### Python Example

```python
import numpy as np
import matplotlib.pyplot as plt

def raised_cosine(alpha, span, sps):

    t = np.arange(
        -span * sps // 2,
        span * sps // 2 + 1
    ) / sps

    h = np.zeros_like(t, dtype=float)

    for i, value in enumerate(t):

        if value == 0:
            h[i] = 1

        elif alpha != 0 and abs(value) == 1 / (2 * alpha):
            h[i] = (
                np.pi / 4 *
                np.sinc(1 / (2 * alpha))
            )

        else:
            numerator = (
                np.sinc(value) *
                np.cos(np.pi * alpha * value)
            )

            denominator = (
                1 - (2 * alpha * value) ** 2
            )

            h[i] = numerator / denominator

    return t, h

alpha = 0.35
span = 8
sps = 8

t, h = raised_cosine(alpha, span, sps)

plt.plot(t, h)
plt.title("Raised Cosine Pulse")
plt.xlabel("Time")
plt.ylabel("Amplitude")
plt.grid(True)
plt.show()
```

### Result

Pulse shaping controls the transmitted signal's spectrum and helps reduce inter-symbol interference.

---

## LAB 5: IMPLEMENT DSDV AND AODV

### Objective

To understand and simulate proactive and reactive routing protocols used in mobile ad hoc networks.

### DSDV Implementation Concept

Each node maintains:
- Destination.
- Next hop.
- Hop count.
- Sequence number.

### Simplified DSDV Routing Table

```text
Destination | Next Hop | Hop Count | Sequence
------------|----------|-----------|---------
A           | A        | 0         | 10
B           | B        | 1         | 12
C           | B        | 2         | 14
```

### DSDV Algorithm: Conceptual Pseudocode

```text
Initialize routing table

For every destination:
    Set destination as unreachable
    Set hop count to infinity

For every neighbor:
    Create route to neighbor
    Set hop count = 1

Periodically:
    Broadcast routing table

When an update is received:
    Compare sequence numbers

    If received sequence number is newer:
        Update route

    Else if sequence numbers are equal:
        Select route with lower hop count

When a link breaks:
    Mark route as unreachable
    Update sequence information
    Advertise route change
```

### AODV Implementation Concept

AODV uses:
- RREQ.
- RREP.
- RERR.

### AODV Pseudocode

```text
When source wants to send data:

    If valid route exists:
        Send data

    Else:
        Broadcast RREQ

        Wait for RREP

        If RREP received:
            Establish route
            Send data

        Else:
            Route discovery fails

When link breaks:

    Generate RERR
    Invalidate broken route
    Notify affected nodes
```

### Comparison

| DSDV | AODV |
|---|---|
| Proactive | Reactive |
| Maintains routes continuously | Discovers routes when required |
| Periodic updates | On-demand discovery |
| Low initial route discovery delay | Route discovery delay |
| More periodic control overhead | Discovery overhead |

### Result

The experiment demonstrates the difference between proactive and reactive routing protocols.

---

## LAB 6: IPv6 AD HOC AND INFRASTRUCTURE NETWORK

### Objective

To create IPv6-based wireless networks in ad hoc and infrastructure modes and evaluate connectivity, delay, latency, and throughput.

### IPv6 Address Example

```text
2001:db8:1::1
2001:db8:1::2
2001:db8:1::3
```

These are documentation-prefix examples, not public production addresses.

### Infrastructure Network

```text
Node A ----\
Node B ----- Access Point ---- Router
Node C ----/
```

### Ad Hoc Network

```text
Node A -------- Node B
   \              /
    \            /
       Node C
```

### Suggested Experiment

1. Create an IPv6-enabled network.
2. Add multiple wireless nodes.
3. Configure IPv6 addresses.
4. Configure infrastructure mode.
5. Test connectivity.
6. Configure ad hoc mode.
7. Test connectivity.
8. Generate traffic.
9. Measure performance.
10. Compare the two modes.

### Useful Linux Commands

Show network interfaces:

```bash
ip link
```

Show IPv6 addresses:

```bash
ip -6 addr
```

Show IPv6 routes:

```bash
ip -6 route
```

Test IPv6 connectivity:

```bash
ping -6 2001:db8:1::2
```

Check wireless interface information:

```bash
iw dev
```

### Performance Parameters

| Parameter | Meaning |
|---|---|
| Connectivity | Whether nodes can communicate |
| Delay | Time taken for packets to travel |
| Latency | Communication response time |
| Throughput | Successfully delivered data per second |
| Packet Loss | Percentage of packets not received |
| Jitter | Variation in packet delay |

### Result

The experiment helps compare IPv6 communication in infrastructure and ad hoc wireless environments.

---

## LAB 7: CONTIKI OS AND IoT/WSN IMPLEMENTATION

### Objective

To understand Contiki OS and implement a basic Internet of Things or Wireless Sensor Network application.

### Introduction to Contiki OS

Contiki is a lightweight operating system designed for resource-constrained networked devices.

It has historically been used for:
- Wireless sensor networks.
- Internet of Things.
- Low-power devices.
- Embedded networking research.

Contiki-NG is a related modern continuation focused on constrained IoT devices.

### Main Features

- Lightweight design.
- Low memory requirements.
- Network protocol support.
- Event-driven execution model.
- Suitable for constrained devices.
- Support for IoT experimentation.

### IoT Architecture

```text
+-------------------+
| Sensor Node       |
| Temperature       |
+---------+---------+
          |
          v
+-------------------+
| Wireless Network  |
+---------+---------+
          |
          v
+-------------------+
| Gateway           |
+---------+---------+
          |
          v
+-------------------+
| Server / Cloud    |
+---------+---------+
          |
          v
+-------------------+
| Monitoring App    |
+-------------------+
```

### Basic IoT Example

A temperature sensor collects readings and sends them to a gateway.

The gateway forwards the data to a server.

The server stores and displays the readings.

### Practical Steps

1. Install the required Contiki or Contiki-NG environment.
2. Configure the simulator or compatible hardware.
3. Create a sensor-node application.
4. Read sensor values.
5. Configure wireless communication.
6. Send readings to a sink or gateway.
7. Observe network behavior.
8. Analyze power and communication performance.

### Result

The experiment demonstrates how lightweight operating systems support sensor-based IoT and wireless sensor network applications.

---

# IMPORTANT FORMULA SHEET

## 1. Wavelength

```text
λ = c/f
```

Where:
- λ = Wavelength.
- c = Speed of light.
- f = Frequency.

## 2. Free-Space Path Loss

```text
FSPL(dB) = 20log10(4πd/λ)
```

For distance in km and frequency in MHz:

```text
FSPL(dB) = 32.44 + 20log10(d_km) + 20log10(f_MHz)
```

## 3. Log-Distance Path Loss

```text
PL(d) = PL(d0) + 10nlog10(d/d0)
```

## 4. Signal-to-Noise Ratio

```text
SNR = Signal Power / Noise Power
```

```text
SNR(dB) = 10log10(Signal Power / Noise Power)
```

## 5. Bits per Symbol

```text
Bits per Symbol = log2(M)
```

Where M is the number of modulation symbols.

## 6. Spectral Efficiency

```text
Spectral Efficiency = Data Rate / Bandwidth
```

Unit: bps/Hz.

## 7. Bit Error Rate

```text
BER = Incorrectly Received Bits / Total Received Bits
```

## 8. Frequency Reuse Ratio

```text
Q = D/R
```

For an ideal hexagonal layout:

```text
Q = √(3N)
```

## 9. Cluster Size

```text
N = i² + ij + j²
```

## 10. Traffic Intensity

```text
A = λH
```

Where:
- λ = Call arrival rate.
- H = Average holding time.

## 11. Packet Delivery Ratio

```text
PDR = Received Packets / Sent Packets × 100%
```

## 12. Packet Loss Ratio

```text
Packet Loss = Lost Packets / Sent Packets × 100%
```

## 13. Throughput

```text
Throughput = Successfully Delivered Data / Time
```

## 14. QPSK Bits per Symbol

```text
log2(4) = 2 bits/symbol
```

## 15. IPv6 Address Length

```text
128 bits
```

## 16. IPv4 Address Length

```text
32 bits
```

---

# IMPORTANT COMPARISONS

## 1. Wired vs Wireless Communication

| Wired | Wireless |
|---|---|
| Uses physical cables | Uses electromagnetic waves |
| Generally more predictable channel | Channel changes with environment |
| Physical cable installation required | Supports mobility |
| Cable can provide strong physical isolation | Wireless signals may be accessible over the air |
| Limited by cable infrastructure | Limited by radio spectrum and propagation |

## 2. Reflection vs Diffraction vs Scattering

| Reflection | Diffraction | Scattering |
|---|---|---|
| Signal bounces from a surface | Signal bends around obstacles | Signal spreads in multiple directions |
| Large smooth surfaces | Edges and obstacles | Small or irregular objects |
| Buildings and walls | Corners and edges | Leaves and rough surfaces |

## 3. Path Loss vs Shadowing vs Fading

| Path Loss | Shadowing | Fading |
|---|---|---|
| Average signal power reduction | Variation due to large obstacles | Rapid signal fluctuation |
| Mainly related to distance | Related to blockage | Related to multipath and movement |
| Large-scale effect | Large-scale variation | Often small-scale variation |

## 4. Rayleigh vs Rician Fading

| Rayleigh | Rician |
|---|---|
| No dominant LOS path | Dominant LOS path |
| Multiple scattered components | Direct and scattered components |
| No dominant component | Uses K-factor |

## 5. FDMA vs TDMA vs CDMA

| FDMA | TDMA | CDMA |
|---|---|---|
| Frequency separation | Time separation | Code separation |
| Different frequency channels | Different time slots | Different spreading codes |
| Guard bands may be used | Guard time may be used | Requires code management |

## 6. Diversity vs Equalization

| Diversity | Equalization |
|---|---|
| Combines multiple signal copies | Compensates channel distortion |
| Reduces fading effects | Reduces ISI |
| Improves reliability | Improves symbol detection |

## 7. Hard vs Soft Handoff

| Hard | Soft |
|---|---|
| Break before make | Make before break |
| Old link is released during transition | Multiple links may temporarily coexist |
| May cause interruption | Can reduce interruption |

## 8. Fixed vs Dynamic Channel Allocation

| Fixed | Dynamic |
|---|---|
| Channels assigned permanently | Channels assigned according to demand |
| Simple | Complex |
| Less flexible | More flexible |

## 9. Mobile IP vs Ordinary IP

| Ordinary IP | Mobile IP |
|---|---|
| IP addressing is associated with network attachment | Supports mobility while maintaining a home address |
| Moving networks may change address and reachability | Uses mobility mechanisms such as registration and tunneling |
| No special mobility agent required | Uses mobility-related mechanisms |

## 10. DSDV vs AODV vs DSR

| DSDV | AODV | DSR |
|---|---|---|
| Proactive | Reactive | Reactive |
| Routing table | Routing table | Source route |
| Periodic updates | RREQ/RREP | Route discovery/cache |
| Routes maintained in advance | Routes discovered when needed | Routes discovered when needed |

## 11. IPv4 vs IPv6

| IPv4 | IPv6 |
|---|---|
| 32-bit | 128-bit |
| Dotted decimal | Hexadecimal |
| Broadcast available | No broadcast |
| Variable header | Fixed 40-byte base header |
| Smaller address space | Vast address space |

## 12. Wi-Fi vs WiMAX

| Wi-Fi | WiMAX |
|---|---|
| IEEE 802.11 | IEEE 802.16 |
| WLAN | Broadband wireless access |
| Local coverage | Wider-area coverage |
| Access point | Base station |

## 13. Wi-Fi vs Li-Fi

| Wi-Fi | Li-Fi |
|---|---|
| Radio waves | Light |
| RF transceiver | Optical transmitter and receiver |
| Can penetrate some walls | Light can be blocked by obstacles |
| Widely deployed | More specialized deployment |

## 14. WSN vs RFID

| WSN | RFID |
|---|---|
| Monitoring | Identification |
| Sensor nodes | Tags and readers |
| Environmental data | Object identity |
| Sensor communication | Radio-frequency identification |

## 15. Traditional Networking vs SDN

| Traditional | SDN |
|---|---|
| Control and forwarding often integrated | Control and data planes separated |
| Device-level configuration | Programmable controller-based control |
| Less centralized automation | Supports centralized logical management |

---

# EXAM PREPARATION GUIDE

## Important Long Questions (8–10 Marks)

The following topics are suitable for detailed preparation:

### Unit 1
1. Explain the architecture of wireless communication with a neat diagram.
2. Explain the evolution of mobile communication from 1G to 5G.
3. Explain the challenges of wireless communication.
4. Explain DSSS and FHSS with diagrams.
5. Explain wireless LAN technologies and standards.

### Unit 2
1. Explain multipath propagation and its effects.
2. Explain different types of small-scale fading.
3. Explain LTI and LTV wireless channel models.
4. Derive the free-space path loss formula.
5. Explain Rayleigh and Rician fading models.
6. Explain path loss and shadowing.

### Unit 3
1. Explain digital modulation techniques.
2. Explain BPSK and QPSK with constellation diagrams.
3. Explain diversity techniques and combining methods.
4. Explain channel equalization and its types.
5. Explain FDMA, TDMA, CDMA, SDMA, and OFDMA.
6. Explain spectral efficiency.

### Unit 4
1. Explain cellular architecture.
2. Explain frequency reuse and cluster size.
3. Derive the frequency reuse ratio.
4. Explain co-channel and adjacent-channel interference.
5. Explain channel allocation strategies.

### Unit 5
1. Explain mobility management and its functions.
2. Explain handoff and its types.
3. Explain Call Admission Control.
4. Explain location update and paging.
5. Explain HLR and VLR.
6. Solve numerical problems on traffic intensity and Erlang B.

### Unit 6
1. Explain Mobile IP architecture and operation.
2. Explain tunneling and encapsulation.
3. Explain IPv6 architecture and compare IPv4 with IPv6.
4. Explain SIP architecture and call flow.
5. Explain DSDV, AODV, and DSR.
6. Compare DSDV, AODV, and DSR.
7. Explain TCP improvements for wireless networks.

### Unit 7
1. Explain 4G architecture and features.
2. Explain OFDM and cyclic prefix.
3. Explain smart antennas and beamforming.
4. Explain cognitive radio.
5. Explain the vision and architecture of 5G.
6. Explain wireless network virtualization.
7. Explain WSN and RFID.
8. Explain Li-Fi.
9. Explain software-defined wireless networking.
10. Explain OpenBTS and open cellular networks.

---

## How to Write a 5-Mark Answer

Use this structure:

1. Definition.
2. Purpose or need.
3. Main components or types.
4. Working principle.
5. Advantages and limitations.
6. Diagram, if relevant.

Example: For a question on AODV:

- Define AODV.
- Mention it is reactive.
- Explain RREQ, RREP, and RERR.
- Draw route discovery.
- Explain advantages and disadvantages.

## How to Write a 10-Mark Answer

Use this structure:

1. Introduction.
2. Definition.
3. Detailed explanation.
4. Architecture or block diagram.
5. Working steps.
6. Types or classification.
7. Advantages.
8. Disadvantages.
9. Applications.
10. Conclusion.

Do not add unrelated material merely to increase answer length. Focus on the exact wording of the question.

---

# GLOSSARY

| Term | Full Form / Meaning |
|---|---|
| WLAN | Wireless Local Area Network |
| WPAN | Wireless Personal Area Network |
| UHF | Ultra High Frequency |
| DSSS | Direct Sequence Spread Spectrum |
| FHSS | Frequency Hopping Spread Spectrum |
| IEEE | Institute of Electrical and Electronics Engineers |
| LTI | Linear Time-Invariant |
| LTV | Linear Time-Variant |
| LOS | Line of Sight |
| NLOS | Non-Line of Sight |
| FSPL | Free-Space Path Loss |
| SNR | Signal-to-Noise Ratio |
| BER | Bit Error Rate |
| SER | Symbol Error Rate |
| PSD | Power Spectral Density |
| BPSK | Binary Phase Shift Keying |
| QPSK | Quadrature Phase Shift Keying |
| QAM | Quadrature Amplitude Modulation |
| ASK | Amplitude Shift Keying |
| FSK | Frequency Shift Keying |
| PSK | Phase Shift Keying |
| ISI | Inter-Symbol Interference |
| SC | Selection Combining |
| EGC | Equal Gain Combining |
| MRC | Maximum Ratio Combining |
| FDMA | Frequency Division Multiple Access |
| TDMA | Time Division Multiple Access |
| CDMA | Code Division Multiple Access |
| SDMA | Space Division Multiple Access |
| OFDMA | Orthogonal Frequency Division Multiple Access |
| OFDM | Orthogonal Frequency Division Multiplexing |
| GoS | Grade of Service |
| CAC | Call Admission Control |
| HLR | Home Location Register |
| VLR | Visitor Location Register |
| PCS | Personal Communications Services |
| IP | Internet Protocol |
| IPv4 | Internet Protocol Version 4 |
| IPv6 | Internet Protocol Version 6 |
| MN | Mobile Node |
| HA | Home Agent |
| FA | Foreign Agent |
| CoA | Care-of Address |
| SIP | Session Initiation Protocol |
| WAP | Wireless Application Protocol |
| MANET | Mobile Ad Hoc Network |
| DSDV | Destination-Sequenced Distance Vector |
| AODV | Ad Hoc On-Demand Distance Vector |
| DSR | Dynamic Source Routing |
| TCP | Transmission Control Protocol |
| RREQ | Route Request |
| RREP | Route Reply |
| RERR | Route Error |
| LTE | Long-Term Evolution |
| 5G NR | Fifth Generation New Radio |
| MIMO | Multiple Input Multiple Output |
| WSN | Wireless Sensor Network |
| RFID | Radio Frequency Identification |
| Li-Fi | Light Fidelity |
| SDN | Software-Defined Networking |
| NFV | Network Functions Virtualization |
| IoT | Internet of Things |
| eMBB | Enhanced Mobile Broadband |
| URLLC | Ultra-Reliable Low-Latency Communication |
| mMTC | Massive Machine-Type Communications |
| EPC | Evolved Packet Core |
| MME | Mobility Management Entity |
| S-GW | Serving Gateway |
| P-GW | Packet Data Network Gateway |
| HSS | Home Subscriber Server |
| RRC | Radio Resource Control |
| PDR | Packet Delivery Ratio |

---

# RECOMMENDED STUDY ORDER

A logical order for understanding the course is:

```text
UNIT 1
Wireless Communication Fundamentals
        |
        v
UNIT 2
Wireless Channel and Fading
        |
        v
UNIT 3
Modulation, Diversity, Equalization
        |
        v
UNIT 4
Cellular Communication and Frequency Reuse
        |
        v
UNIT 5
Mobility and Handoff
        |
        v
UNIT 6
Mobile IP, TCP, and Routing
        |
        v
UNIT 7
4G, 5G, IoT, SDN, and Advanced Technologies
        |
        v
LABORATORY
Simulation and Implementation
```

## Suggested Revision Strategy

For each unit:

1. Learn the definition of every major term.
2. Understand the working principle.
3. Practice drawing the diagrams without looking.
4. Memorize important comparisons.
5. Solve numerical problems.
6. Practice writing 5-mark and 10-mark answers.
7. Revise the unit after a few days.
8. Attempt previous TU questions if available.

---

# REFERENCE MATERIALS

These notes are introductory, exam-oriented explanations. For deeper study and verification, consult:

1. Vijay Garg — *Wireless Communications and Networking*.
2. John W. Mark and Weihua Zhuang — *Wireless Communications and Networking*.
3. Jochen Schiller — *Mobile Communications*, 2nd Edition.
4. Simon Haykin, Michael Moher, and David Koilpillai — *Modern Wireless Communications*.
5. David Tse and Pramod Viswanath — *Fundamentals of Wireless Communication*.
6. NPTEL — Introduction to Wireless and Cellular Communications.
7. Official TU BSc CSIT curriculum, 2079.

---

# FINAL NOTE

This document covers the listed CSC331 theory and practical topics in an organized study format. It is intended to help with conceptual understanding and examination preparation.

For university examinations, always follow:
- The exact wording of the question.
- The terminology used by your prescribed textbook.
- The diagrams and notation taught by your instructor.
- The official TU course syllabus.

Do not treat illustrative numerical values, simulator observations, or simplified diagrams as universal real-world measurements.
