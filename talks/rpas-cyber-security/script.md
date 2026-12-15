---
module: rpas-cyber-security
wpm: 150
---

# Cyber Security for Internet-Linked RPAS Operations - script

[NOTE] Instructor notes for the lesson, converted from the Claude Slides deck. render_slides.py --serve attaches each slide's lines to it as presenter notes by the [SLIDE n] directions, so the numbers must match slides.md. [NOTE] lines (the graphic ideas) are left out of the presenter notes.

## [00:00] Why the network is part of the aircraft

[SLIDE 1]

Open by asking the class: who has flown a drone where the pilot was not within radio range of the aircraft? With docked and remote operations, the “radio link” is now an internet path through a carrier, a cloud service or a VPN, and every one of those hops can fail or be attacked.

[NOTE] Graphic idea: if you have a photo of your own dock installation or a companion-computer setup, it works well here in place of the abstract signal graphic.

Regulatory references in this module are CARs Part IX and its Standard 922, Transport Canada advisory circulars, and related federal law. Check the current consolidated CARs before each delivery, since Part IX was substantially amended in November 2025.

[SLIDE 2]

Use these four outcomes as the competency checklist for the module. Learners should be able to explain the process, not just define terms.

These align with the TP 15530 (Level 1 Complex knowledge requirements) items on C2 links: lost link recovery and contingencies, the suitability of radio, cellular or satellite C2 links, latency versus bandwidth, ISP and power redundancy for internet-based ground control stations, and identifying single points of failure.

[NOTE] Graphic idea: a four-step icon row (map, shield, gear, siren) works as an alternative to cards.

[SLIDE 3]

Introduce these four terms before the architecture slide so students can name what they see later in the lesson.

Jamming is a denial attack on the radio spectrum. It doesn’t need any access to your systems, only a transmitter in range. Operating a jammer is prohibited under the Radiocommunication Act (see the threats slide).

Spoofing is a deception attack. GNSS spoofing broadcasts counterfeit satellite signals; network spoofing forges the identity of a trusted device. MAVLink 2 signing defeats command spoofing. GNSS spoofing is countered by cross-checking sources (inertial navigation, multiple receivers, visual position).

Phishing targets people rather than equipment, and it is the most common way real-world attackers get in. For a docked or cloud-managed operation, a stolen pilot password can be as dangerous as a hijacked radio link. Multi-factor authentication is the main defence.

DDoS (distributed denial of service) is the internet equivalent of jamming: the operator doesn’t lose the aircraft’s radio, but loses the server or network path that carries C2. To the pilot, it looks the same as any other lost link.

Quick check: ask students to sort the four into “denial” (jamming, DDoS) and “deception” (spoofing, phishing) attacks.

[SLIDE 4]

This is the anchor graphic for the whole lesson. Return to it on later slides and ask students to point at the hop each threat or control applies to.

Data flows to trace on the diagram: command and control, telemetry, live video, mission uploads, GNSS corrections (NTRIP), software updates and flight logs. Each flow can take a different path; for example, DJI Dock video and telemetry may route through the vendor cloud while the local dock-to-aircraft radio link is separate.

Activity: print this diagram, and have small groups mark trust boundaries (where data crosses from a network you control to one you don’t) and single points of failure. TP 15530 specifically asks Level 1 Complex candidates to identify single points of failure and to explain ISP and power redundancy for internet-based ground control stations.

[SLIDE 5]

Framing for students: neither model is automatically more secure. Proprietary systems shift the cyber work to the vendor, and the operator’s job becomes identity, access, data governance and update control. Open-source systems give full visibility and control, and the operator owns every layer.

Discussion prompts:
• Proprietary: how do you verify a security claim you can’t inspect? Point students to the vendor questions in the Cyber Centre’s ITSAP.00.143: secure by design and by default, independent vulnerability testing, a software bill of materials (SBOM), validated cryptography, the update and rollback process, encryption of imagery, and cloud use.
• Open-source: “many eyes” only helps if someone is looking. ITSAP.00.143 recommends that open-source code in self-built drones be audited by a verified organization, with strong encryption, redundant and fail-safe systems, documentation and logging.
• For a public-sector or critical-infrastructure client, which model would be easier to get approved, and what evidence would you need for each?

The same analysis method applies to both: map the components, trust boundaries and data flows, then decide who is responsible for each control.

Verify current product features before class; vendor offerings (for example on-premises server options and data modes) change between firmware releases.

The next slide shows the architecture diagram drawn for each model, shaded by who is responsible for securing each hop.

[SLIDE 6]

This is the graphic from the previous slide’s notes: the five-hop architecture from slide 4, drawn once for each model, with each hop labelled and shaded by who is responsible for securing it.

How to use it: ask students to count the dark boxes in each row. In the proprietary model the operator owns fewer hops, but still owns the two most commonly attacked ones: the pilot’s accounts and the carrier link. In the open-source model the operator owns everything, including choosing which ArduPilot and Rpanion releases to trust.

The dock is shown as shared: the vendor writes the firmware, but the operator is responsible for the physical site, power, network connection and who can reach the maintenance ports.

“Vendor secures it; you verify” is the key phrase for proprietary systems. The operator is still accountable under its RPOC for the whole operation, so it needs evidence (ITSAP.00.143 vendor questions, SBOM, update and rollback process) rather than assumptions.

Optional variation: if the operator self-hosts DJI’s server using the Cloud API or an on-premises option, the Cloud box changes to “You.” Ask students what that adds to their workload.

## [05:56] The regulatory frame

[SLIDE 7]

Key teaching point: the regulations treat the C2 link as part of the RPAS (Standard 922 notes to 922.05 and 922.06 say C2 links are part of the system for limitations purposes). There is no separate cyber rule, so a cyber event is analysed as a link failure, a containment failure or a control-station failure.

Standard 922, Table 1 (922.01) maps CAR 901.87 BVLOS operations to 922.08, 922.09, 922.10 (detect, alert and avoid) and 922.11, with 922.07 and 922.12 added for the small-RPA sparsely-populated case.

922.09(1)(a): failure combinations that could cause loss of control must be shown to be “remote or less.” 922.09(1)(b): the RPA must behave “predictably and consistently if positive control is lost.”

Lower-risk BVLOS (in force November 4, 2025) requires a Level 1 Complex pilot certificate and an RPAS Operator Certificate (RPOC) with policies and procedures that reflect the size and complexity of the operation.

Always check the current consolidated CARs on the Justice Laws site before teaching section numbers.

[SLIDE 8]

AC 901-002 (Issue 02, effective November 4, 2025): “Guidance on Manual Development for RPOC Holders.” In Appendix A, the operations manual template: s.9.0(4)(e) “Loss of C2 (CAR 901.32 and OSO 9, 15, 22)” with sub-items for direct radio C2, satellite/cell/repeater/internet, and fly-away; s.9.0(4)(k) other interference (electromagnetic environment); s.8.1(12) handovers between pilots and between ground control stations. The OSO references are the SORA operational safety objectives used in AC 903-001.

AC 903-001 (Issue 02): “RPAS Operational Risk Assessment.” Its applicability exclusions say it does not address security risks not confined by the airworthiness of the systems, giving the example that C2 link protection from interference is addressed, but protection of the GCS from external malicious interference is not. This is the most useful sentence in TC guidance for this lesson: it tells students the cyber gap is officially theirs to fill.

TP 15530 (Knowledge requirements, Level 1 Complex), Section 2, “Data and command and control (C2) links.”

Activity: give students the AC 901-002 template headings and have them draft a one-paragraph “Loss of C2: internet link” procedure for a dock operation.

## [08:13] Threats, links and controls

[SLIDE 9]

Each card is tagged with the part of the confidentiality, integrity and availability (CIA) triad it attacks, plus “access,” which is how most attacks start. For flight safety, integrity and availability usually matter most; confidentiality matters most for privacy and client obligations.

Teaching tip: a network fault and an attack can produce identical symptoms. Students should not try to diagnose the cause in flight; they execute the approved C2 contingency, then investigate on the ground.

The Cyber Centre’s ITSAP.00.143 lists the same core threats: drones as untrusted devices on your network, GNSS jamming and spoofing, takeover of control from the authorized operator, theft of credentials and encryption keys, extraction of images, metadata and operator location, and malware injection.

Jamming and the law (Radiocommunication Act, administered by ISED): interfering with or obstructing radiocommunication without lawful excuse is an offence, and ISED prohibits the possession, sale and use of jammers. Two points for students: an operator may not use a jammer to “protect” a site or counter another drone (counter-drone mitigation is reserved for authorized federal agencies), and suspected interference with your own C2 or GNSS should be reported to ISED, with logs preserved. Confirm the exact section numbers on the Justice Laws site before citing them.

[NOTE] Graphic idea: overlay T1 to T6 as numbered pins on the architecture diagram from slide 4.

[SLIDE 10]

Field names and sizes follow the MAVLink serialization guide (mavlink.io/en/guide/serialization.html). Multi-byte fields are little-endian. Packet length runs from 12 bytes (no payload, unsigned) to 280 bytes (full payload, signed). MAVLink 1, for comparison, uses magic 0xFE, has no flags fields, has a 1-byte message ID and tops out at 263 bytes.

Draw attention to the last column: only one field provides any security, and it is optional.

Field notes:
• incompat_flags: “A MAVLink implementation must discard a packet if it does not understand any flag in the incompat_flags field.” 0x01 (MAVLINK_IFLAG_SIGNED) is the signing flag. compat_flags, by contrast, can be ignored if not understood.
• sysid and compid are how a GCS and autopilot recognize each other. In the tabletop scenario, the “second ground station” appears because a new sysid starts sending heartbeats.
• msgid is 24 bits (0 to 16,777,215), so MAVLink 2 can define far more message types than MAVLink 1. Common ones: HEARTBEAT (I’m alive), COMMAND_LONG (do this now), SET_MODE, MISSION_ITEM_INT, PARAM_SET.
• payload: fields are ordered largest-first on the wire (8-byte, then 4, 2, 1). MAVLink 2 must trim trailing zero bytes before sending (never the first byte), so length varies.
• checksum: CRC-16/MCRF4XX over everything except the magic byte and the signature. A per-message CRC_EXTRA value, computed from the message definition, is added so a mismatch in message definitions shows up as a bad CRC. Anyone can compute it, so it is not protection against a deliberately altered packet.
• signature: covered in detail on the next slide.

Activity: open a telemetry log (.tlog) in Mission Planner, or use the Wireshark MAVLink dissector described in the mavlink.io guide, and have students find a HEARTBEAT and a COMMAND_LONG and read the sysid of each sender.

Sources: mavlink.io/en/guide/ and mavlink.io/en/guide/serialization.html

[SLIDE 11]

How the signature works (mavlink.io, Message Signing):
• 13 bytes: link ID (1 byte, normally the channel), timestamp (6 bytes, in 10-microsecond units since 1 January 2015 GMT), and signature (6 bytes).
• The signature is the first 48 bits of a SHA-256 hash of the 32-byte secret key followed by the header, payload, CRC, link ID and timestamp.
• A receiver must discard a signed packet if the signature doesn’t match, if its timestamp is older than the previous packet from the same stream (system ID, component ID and link ID), or if it is more than one minute behind the receiver’s own time. This is what defeats replay: a recorded “disarm” command can’t simply be re-sent later.
• Rules for accepting unsigned packets are left to each system. The spec gives examples such as a local USB or wired Ethernet cable, and RADIO_STATUS packets. A system that accepts incorrectly signed packets must show a highly conspicuous “unsafe” warning.

Key handling (mavlink.io):
• The key is 32 bytes, kept in persistent storage on both ends, and must never be exposed through MAVLink parameters or logs.
• It is loaded with the SETUP_SIGNING message, which should only be sent over a secure link such as USB or wired Ethernet, never broadcast or forwarded.
• Generate it from a passphrase run through SHA-256, or from a random key generator.

ArduPilot specifics (ardupilot.org, MAVLink2 Signing):
• Signing applies to non-USB serial ports set to MAVLink 2 (protocol option 2). “Communication with any serial port using MAVLink 1 is not protected.”
• It controls whether the autopilot responds to commands. Telemetry downlink is unaffected, so a link without the key still receives telemetry.
• USB is unaffected, so anyone with a USB cable can connect, then erase or change the key. Teaching point: physical access to the flight controller defeats signing, which is why dock and airframe physical security matter.

Setup in Mission Planner: set the telemetry port to MAVLink 2; connect; SETUP › Advanced › MAVLink Signing; ADD a key; press USE while connected to load it onto the autopilot; check status under Stats in the comm-port drop-down. If parameters don’t download after connecting, the GCS doesn’t have the right key. Use Disable Signing to remove it.

Demonstration idea: in a lab with ArduPilot SITL, show a second GCS connecting to an unsigned UDP stream and seeing the same telemetry, then enable signing and show that its commands are ignored while telemetry still arrives. Use only your own simulated or lab equipment.

[SLIDE 12]

Key message: the MAVLink standard defines signing (authentication) but not encryption (confidentiality). ArduPilot’s own documentation is explicit that signing “does NOT encrypt the data, just merely controls if the autopilot will respond to MAVLink commands or not.” Encryption is always provided by the transport underneath.

Another endpoint risk: in ArduPilot, USB connections are exempt from signing, so anyone with physical access to the flight controller can connect and erase or change the signing key. The mavlink.io guide also says the key must never appear in parameters or logs, and that SETUP_SIGNING should only be sent over a secure link such as USB or wired Ethernet.

Common ways to encrypt MAVLink in practice:
• VPN between the GCS and the companion computer: WireGuard, ZeroTier, OpenVPN or IPsec. This is the usual method for internet-linked operations and is supported in Rpanion-server. It encrypts the whole internet path, including video if it runs in the same tunnel.
• Encrypted telemetry radios: many long-range radios (for example RFD900x or Microhard modules) offer AES encryption on the radio hop. This protects only the local radio segment, not an internet backhaul.
• TLS (HTTPS or secure websockets): used by web-based and vendor cloud GCS, such as DJI FlightHub 2. Data is encrypted between the browser and the server, but decrypted at the server, so the cloud provider and anyone who compromises the account can see it.
• Research and vendor-specific schemes that encrypt the MAVLink payload itself exist, but they are not part of the MAVLink standard and both ends must support them.

Implications to discuss:
1. Hop by hop, not end to end. Data is decrypted at each endpoint. The serial link from Rpanion to the flight controller is plain text, which is why physical security of the dock and airframe matters.
2. Encryption is not authorization. A VPN decides which devices can join; it does not stop a compromised device on the VPN from sending commands. MAVLink 2 signing on the autopilot is the second layer. Use both.
3. Key management becomes an operational task: who holds the keys, where they are stored, how they are rotated and how they are revoked when a laptop is lost or a staff member leaves. Losing the signing key can lock the GCS out of the aircraft, so the recovery process belongs in the maintenance procedures.
4. Performance: a VPN adds header bytes to every packet (WireGuard adds about 60 bytes over IPv4) and needs a moment to re-establish after a cellular handoff or satellite dropout. On very low-bandwidth satellite links, that overhead can be significant. Measure latency with the VPN on before setting lost-link timers.
5. Privacy: encrypting the link protects video and position data that may be personal information under PIPEDA or provincial privacy law.

Demonstration idea: in a lab with ArduPilot SITL, capture traffic with Wireshark (it has a MAVLink dissector) on an unencrypted UDP link and show the readable messages, then repeat inside a WireGuard tunnel and show only encrypted packets. Use only your own lab equipment.

[SLIDE 13]

Neither link is “more secure” by default. The question for students is: what is the primary path, what is the backup, and what happens when both are gone?

Performance terms to define (TP 15530 asks Level 1 Complex candidates to distinguish latency and bandwidth): latency is the delay for a command or response; bandwidth is how much data per second; packet loss is data that never arrives; jitter is variation in delay. Video usually degrades before essential C2 does, which can hide a C2 problem.

TP 15530 also asks candidates to explain ISP redundancy and power redundancy for internet-based ground control stations: for example, two carriers on the dock modem, or cellular as primary and satellite as backup, with a UPS at the remote site and at the pilot’s workstation.

Many BVLOS sites (pipelines, mines, northern communities, agriculture) have weak cellular coverage, so satellite backhaul is common. Do a site coverage survey at operating altitude, not just at the dock.

[NOTE] Graphic idea: a simple chart of measured latency over a test flight, with the lost-link threshold drawn as a line.

[SLIDE 14]

Authentication asks “who are you?” Authorization asks “what may you do?” Shared accounts destroy accountability: after an incident you cannot tell who launched the aircraft or changed the failsafe.

This table is a starting point; adapt it to your RPOC structure. Ask students: who in your organization should be able to change lost-link behaviour, and how does that change get approved and recorded? That approval path belongs in the RPOC manuals (AC 901-002 covers the operations manual and the maintenance control manual).

DJI Dock: FlightHub 2 organizations and projects support role-based permissions; check which roles can control the aircraft versus view only. ArduPilot + Rpanion: the Rpanion web interface, the companion computer’s SSH login and the VPN keys are all separate credentials to manage.

[NOTE] Graphic idea: a role-permission matrix (as shown) is clearer for students than icons.

[SLIDE 15]

Walk through from outside in. Ask students which layer an attacker would hit first for each of the six threats (T1 to T6). Most real compromises start at the physical or account layer, not with sophisticated radio attacks.

Encryption protects the path, not the endpoints: an encrypted VPN does nothing if the pilot’s laptop is compromised or the password is stolen.

Physical security is cyber security: an unattended dock on a remote site may be easier to reach by walking up to it than over the internet.

These controls line up with the Cyber Centre’s ITSAP.00.143 recommendations: dedicated controller, isolated drone network, strong encryption in transit, updates in an isolated environment, disabling default cloud connections where they aren’t needed, VPN, intrusion detection and logging.

[NOTE] Graphic idea: draw these as concentric rings around the aircraft if you prefer the “onion” visual.

[SLIDE 16]

The safety assurance declaration under Part IX covers a specific RPAS configuration. A firmware update to the dock, the autopilot, Rpanion or the GCS software can change C2 behaviour, failsafe defaults or containment. Treat it like any other change to the aircraft.

AC 901-002 includes the maintenance control manual (CAR 901.221), and manufacturer amendments that affect operations. Ask students where the parameter backup and version record would live in their manuals.

ArduPilot specifics: save a full parameter file before and after any update and compare them; check FS_GCS_ENABLE and related failsafe parameters, fence settings and RTL altitude.

DJI specifics: vendor updates may be pushed through the cloud. Decide who can approve them and whether the fleet updates all at once or one unit first.

Supply chain: ITSAP.00.143 suggests asking vendors for a software bill of materials (SBOM), independent vulnerability testing and their update and rollback process.

## [21:12] Operating it

[SLIDE 17]

Steps 1 and 2 are the pilot’s; steps 3 to 5 involve the wider organization. The colour change marks that hand-off.

Detection cues to teach: an unrecognized second ground station or system ID, a mission or mode change no one commanded, repeated login or MFA prompts, GNSS position jumps or disagreement between sources, unexplained loss of telemetry while video continues (or the reverse).

Stabilize: execute the Loss of C2 procedure in the operations manual (AC 901-002 template item “Loss of C2,” which covers satellite, cell and internet links and fly-away). Do not try to diagnose a cyber cause in flight. If positive control is in doubt, treat it as lost.

Notify: follow Part IX requirements for fly-aways and the RPOC procedures; in controlled airspace, the appropriate ATS unit must be notified without delay. Then report internally, and where applicable to police (Criminal Code), ISED (radio interference) or the Privacy Commissioner (data breach). Confirm the exact CAR references against the current consolidated regulations.

Drill format: present the scenario on the next slides verbally and have each student state their immediate flight action within 30 seconds.

[SLIDE 18]

Hand this out as a printable card. Students can add it to their RPOC operations manual as part of normal procedures, alongside the existing pre-flight checks.

Ask students which items a docked, unattended operation can verify remotely, and which need someone on site (for example, physical tamper checks may rely on cameras and alarms).

The GNSS item connects to NAV CANADA NOTAMs: GPS interference testing and outages are published by NOTAM.

[NOTE] Graphic idea: turn this into a laminated two-column card with your organization’s branding.

[SLIDE 19]

Run this in small groups for 10 to 15 minutes, then debrief.

Expected answers:
Q1: treat positive control as lost; execute the Loss of C2 procedure (for example, command RTL or land if commands are still accepted, or rely on the programmed failsafe, or flight termination if the RPA is heading outside the operational volume). Do not try to “fight” the intruder in the GCS.
Q2: ATS if containment is lost or in controlled airspace; accountable executive and operations manager; client; police if unauthorized access is suspected. Preserve the autopilot dataflash log, GCS tlogs, Rpanion and VPN logs, and modem logs.
Q3: likely causes are an unsigned MAVLink UDP port reachable from the internet, or a shared or stolen VPN key. MAVLink 2 signing would have rejected the injected command; a VPN with no open inbound ports would have stopped the connection.

Variation for DJI Dock: replace the second GCS with an unexpected login from an unfamiliar location on the FlightHub 2 account, followed by a mission change.

[SLIDE 20]

Closing message. Ask each student for one control and one contingency they would add to a remote dock operation’s concept of operations before they leave.

Key takeaways to repeat: map the chain; protect access; verify contingencies before launch; respond flight-first, then contain, recover and report.

[SLIDE 21]

Links:
CARs Part IX: laws-lois.justice.gc.ca/eng/regulations/SOR-96-433/
Standard 922: tc.canada.ca/en/corporate-services/acts-regulations/list-regulations/canadian-aviation-regulations-sor-96-433/standards/standard-922-rpas-safety-assurance
AC 901-002: tc.canada.ca/en/aviation/reference-centre/advisory-circulars/advisory-circular-ac-no-901-002
AC 903-001: tc.canada.ca/en/aviation/reference-centre/advisory-circulars/advisory-circular-ac-no-903-001
TP 15530: tc.canada.ca/en/aviation/publications/knowledge-requirements-pilots-remotely-piloted-aircraft-systems-level-1-complex-operations-tp-15530
2025 changes: tc.canada.ca/en/aviation/drone-safety/2025-summary-changes-canada-drone-regulations
ITSAP.00.143: cyber.gc.ca/en/guidance/cyber-security-considerations-drone-use-itsap00143

Technical (non-regulatory) references for the ArduPilot material:
ArduPilot MAVLink2 signing: ardupilot.org/copter/docs/common-MAVLink2-signing.html
MAVLink developer guide: mavlink.io/en/guide/ (see Serialization and Message Signing)
Rpanion-server documentation.

Add your internal course outlines (for example AERO 202 and AERO 209) here if you want students to cross-reference them.
