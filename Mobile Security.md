**Mobile Security**

- personal data hub: concentrated storage
- always connected: constant connection to several networks
- physical mobility: risk of loss, theft
- resource limits: limited procesing power, battery
- app ecosystem: diverse sources

**Threats**

- Social Engineering
    - phishing, malicious apps
- Network Attacks
    - man-in-the-middle, rogue access points
- Malware & APTs
    - banking trojans, spyware

**High-Risk Vectors**

- Unsecured Wi-Fi networks
- Malicious apps
- Unpatched vulnerabilities
- Physical device loss

**Impact**

- financial loss
- data theft

**First Mobile Malware: Cabir**

- targeting Symbian OS
- spread via bluetooth
- displayed “Caribe” on startup
- Mabir: spread via MMS

**FluBot**

- Fake SMS about package delivery
- malicious app installation request
- requests accessibility permissions
- spreads via contact list access
- cryptocurrency theft
- widespread infections (Spain, FInland)
- banking credentials stolen
- taken down by Europol

**Pegasus Spyware**

- zero-click exploitation
- targeted journalists, activists, politicians
- complete device compromise

**DarkSword**

- JavaScript on malicious websites
- no app install needed
- on IOS
- RCE → Sandbox Escape → Kernel Privilege Escalation

**SparkCat**

- malicious SDK embedded in otherwise legitimate apps
- published on both Google Play and App Store
- used on-device OCR to scan the user’s screenshots
- infected apps downloaded hundreds of thousands of time
- banking credentials, cryptocurrency

**Mobile Authentication Evolution**

**- 1990s-2000s**
    - Password only
    - Text passwords
    - Simple PINs
    - Patterns
**- 2010s+**
    - two-factor auth
    - biometrics
    - hardware tokens
    - passkeys
**- Future?**
    - passwordless
    - continuous auth
    - context-aware

Strong security often comes at the cost of convenience, while maximum usability may compromise protection

**Security Features Compared**

- **Both**:
    - app sandboxing
    - encrypted storage
    - runtime permissions
    - central app stores
    - app signing
- **Android**:
    - custom permissions
    - background services
    - side-loading apps
    - hardened versions (GrapheneOS, CalyxOS)
- **iOS**
    - stricter app review
    - app tracking transparency
    - limited background events
    - alternative stores (EU)
    - faster updates (patches)

**Mobile Network Security Landcsape**

- **Cellular**: 3G/4G/5G, encrypted by default
- **Wi-Fi**: various securitx standards (WEP → WPA3)
- **Bluetooth**: short-range, pairing-based security
- **NFC**: contactless payments, secure element (NFC relay attack)
- **Satellite**: previously only custom frequencies and protocols, now Starlink can use LTE

**Public Wi-Fi**

- Dangers:
    - man-in-the-middle attacks
    - evil twin networks
    - packet sniffing
- Protections
    - HTTPS - TLS certificate validation
    - Disable auto-connect
    - VPN

**VPNs**

- Benefits:
    - hides IP from visited sites
    - encrypts traffic from ISP
    - bypasses geo-restrictions
    - protection on public wifi
- Limitations:
    - sites may still track you (fingerprinting)
    - VPN provider can see traffic
    - Slower connection

**Mobile Network Evolution**

- **2G**
    - weak crypto
    - no network authentication
    - inter-core network builds upon trust
- **3G**
    - improved ciphers
    - Same inter-core network
    - IMSI catcher - privacy risk
    - Downgrade attacks
- **4G**
    - strong cryptography
    - new inter-core network
    - downgrade attacks still possible
    - Attacks are harder, but not impossible
- **5G**
    - enhanced privacy features (depends on the provider)
    - Phone tracking requires fake base station
    - Downgrade attacks still possible

**Secure Boot Process**

- **Android**
    - Primary Bootloader
    - Secondary Bootloader
    - Android Bootloader
    - Linux Kernel
- Chain of trust:
    - hardware root of trust
    - verify the signature of the next stage
    - continue to the next stage, repeat
- **iOS**
    - Boot ROM
    - Low-Lebel Bootloader
    - Apple iBoot
    - iOS Kernel

**Encrypted Storage Implementation**

- Full Disk Encryption
    - entire device encrypted
    - single key for all data
    - boot-time protection
- File-Based Encryption
    - different keys per file
    - granular access control
    - better performance

**Embedded and IoT Devices**

- **Embedded**
    - purpose built computers
    - limited resources
    - real-time operations
- **IoT**
    - connected embedded devices
    - internet connectivity
    - sensor integration

**Incidents**

- Mirai Botnet
- Casino hacked through IoT fish tank
- Medical device vulnerabilities
- Eufy webcam data leak
- Pagers
- BadBox 2.0 (pre-installed backdoor on cheap Android TV boxes)

**Attack surfaces**

- physical
- side-channel
- invasive

**Measures**

- secure enclosures
- tamper-evident seals
- protected ports
- security fuses

**Accessing your smart devices**
- **Local only access**
    - minimal attack surface
    - no remote access
- **VPN**
    - encrypted traffic
    - user authentication
    - only one entry point
    - Mesh VPNs: simpler setups
    - server setup/management
    - additional app required
    - provider trust
- **Cloud Tunnels**
    - no open inbound ports
    - hides public IP
    - provider security
    - provider trust (can even read HTTPS traffic)
    - potential cost
- **Port forwarding**
    - no third party reliance
    - potentially lower latency
    - highest risk
    - direct internet exposure
- **Vendor cloud**
    - easy setup
    - no user network config
    - relies on vendor
    - privacy concerns
    - vendor breach risk
    - service discontinuation