**Physical security**

- getting/preventing access to the target’s IT infrastructure
- **blue team**: tries to safeguard the system
- **red team**: tries to breach these preventive measures
- need to think holisticly
- physsec devices are increasigly network-attached → new attack surface
- wireless IP cameras → interference attacks like jamming or spoofing

**Layers**

- **Access control**: ensuring only authorized access to the secured area
- **Surveillence**: live and/or recorded monitoring of the secured area
    - helps with breach containment
- **Alarms**
    - helps timely countermeasures
    - can introduce new attack surfaces

**Steps of penetration**

- **Reconnaissance**
    - [[OSINT]] (Maps, Social media)
    - walk in the area
    - taking photos
    - getting hold of the daily routine
    - trivial access if target is in a shared space
    - spy devices (laser microphone)
    - SIGINT: gain access to wireless networks remotely
**- Social engineering**
    - planting disinformation to break in
    - planting malicious devices
- **Break-in**
    - tailgaiting / piggybacking
    - doors are often not even locked
    - card skimming: cloning NFC cards
    - infiltration: getting in as a new hire
    - pickpocketing
    - lockpicking
    - PIR motion sensor detects body heat → space blanket hides it
    - under door tool
    - REX: auth in but no auth out, usually PIR → can be tripped with vapor cloud
    - Key boxes for fire department → pickable, brute-forcable
    - Common keys: key bumper
- **Exploitation**
    - reading passwords in plain sight
    - hotplug attack: keystroke injection attack
    - installing a keylogger device
    - leaving malicious devices around
    - network implants → remote access granted
    - stealing unencrypted data
    - gaining unauthorized access
- **Getting out**
    - REX - no REX
- **Cash out**

**Techniques for blue team**

- seperate physsec network from normal network → VLAN, fireworks, physically diff. network
- monitor the network
- no wireless wherever possible
- firmware updates
- only put on the internet what needs to be there
- don’t keep security perimeter doors open
- be aware of tailgating
- can’t completely seperate IT and facility management → holistic security approach
- hybrid PIR/REX sensors
- skimming: RFID blocking wallet
- bluetooth tags: AirGuard
- continuous re-evaluation of attack vectors and surfaces
- 3rd party audits
- look out for insider threats