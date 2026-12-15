---
marp: true
theme: fossuav
paginate: true
footer: "Cyber Security for Internet-Linked RPAS Operations"
---

<!-- _class: dark cover -->
<!-- _paginate: false -->
<!-- _footer: "" -->

<style>
/*
 * Deck palette and components, layered over the repo's fossuav theme
 * (render_slides.py always applies fossuav.css). 1280x720, sized from the
 * original 1920x1080 Claude Slides deck at two thirds scale.
 */
@import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400..700&family=IBM+Plex+Sans:wght@400;600&family=JetBrains+Mono:wght@400;600&display=swap');

:root {
  --navy: #0F1B2A; --navy2: #1B2B40; --paper: #F4F2EC; --paper2: #E8E4DA;
  --card: #FBFAF6; --ink: #14202E; --body: #4A5568; --orange: #E8833A;
  --orange-dk: #A84E16; --blue: #3D6E99; --mist: #BFD0DE; --line: #DDD8CC;
}

section {
  background: var(--paper); color: var(--ink);
  font-family: 'IBM Plex Sans', 'DejaVu Sans', Arial, sans-serif;
  font-size: 16px; line-height: 1.45; letter-spacing: 0;
  padding: 50px 84px 54px;
  display: flex; flex-direction: column; justify-content: flex-start;
}
section.dark { background: var(--navy); color: var(--paper); }
section.alt { background: var(--paper2); }
section.accent { background: var(--orange); color: var(--navy); justify-content: center; }

section h1, section h2, section h3 {
  font-family: 'Space Grotesk', 'DejaVu Sans', Arial, sans-serif;
  font-weight: 700; letter-spacing: -0.01em; color: var(--ink); border: 0; padding: 0;
}
section h1 { font-size: 66px; line-height: 1.04; margin: 0; }
section h2 { font-size: 40px; line-height: 1.1; margin: 0 0 24px; }
section h3 { font-size: 20px; line-height: 1.2; margin: 0 0 6px; }
section.dark h1, section.dark h2, section.dark h3 { color: var(--paper); }
section p, section li { color: var(--body); margin: 0; }
section.dark p { color: var(--mist); }
section strong { color: inherit; font-weight: 600; }

section::after { color: var(--body); font-size: 12px; right: 30px; bottom: 18px; }
section footer { color: var(--body); font-size: 12px; left: 84px; bottom: 18px; }
section.dark::after, section.dark footer { color: var(--mist); }
section.accent::after, section.accent footer { color: var(--navy); }

.eyebrow { display: block; font-family: 'JetBrains Mono', monospace; font-size: 15px;
  letter-spacing: 0.08em; text-transform: uppercase; color: var(--orange-dk); margin: 0 0 8px; }
section.dark .eyebrow { color: var(--orange); }
.lede { display: block; font-size: 20px; line-height: 1.4; color: var(--body); margin: 0 0 26px; }
section.dark .lede { color: var(--mist); }
.mono { font-family: 'JetBrains Mono', monospace; }
.fill { flex: 1; }

/* blocks: every component is div and span, so each child span is a block */
.card > span, .node > span, .threat > span, .ref > span, .layer span { display: block; }
.h { font-family: 'Space Grotesk', 'DejaVu Sans', Arial, sans-serif; font-weight: 700;
  font-size: 20px; line-height: 1.2; color: var(--ink); margin: 0 0 6px; }
section.dark .h { color: var(--paper); }
.txt { color: var(--body); }
section.dark .txt { color: var(--mist); }
.effect { color: var(--ink); margin-top: 8px; }

.grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
.grid3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 18px; }
.grid4 { display: grid; grid-template-columns: 1fr 1fr 1fr 1fr; gap: 16px; }
.mt { margin-top: 26px; }
.card { background: var(--card); border: 1.5px solid var(--line); border-radius: 10px;
  padding: 18px 20px; display: flex; flex-direction: column; }
section.dark .card { background: var(--navy2); border-color: #2C3F58; }
.card .tag, .node .tag { font-family: 'JetBrains Mono', monospace; font-size: 15px;
  font-weight: 600; color: var(--orange-dk); margin: 0 0 6px; }
section.dark .card .tag { color: var(--orange); }
.card.hot, section.dark .card.hot { border: 2px solid var(--orange); }

/* chain diagrams */
.chain { display: flex; flex-direction: row; align-items: center; gap: 7px; }
.arrow { flex: none; width: 37px; height: 19px; background: var(--blue);
  clip-path: polygon(0 35%, 60% 35%, 60% 0, 100% 50%, 60% 100%, 60% 65%, 0 65%); }
.arrow.hot { background: var(--orange); }
.node { flex: 1; min-width: 0; box-sizing: border-box; background: var(--card);
  border: 1.5px solid var(--blue); border-radius: 10px; padding: 14px 13px;
  display: flex; flex-direction: column; justify-content: center; min-height: 130px; }
.node .tag { color: var(--blue); font-weight: 400; }
.node .sub { font-size: 16px; line-height: 1.35; color: var(--body); }
.node.edge { background: var(--navy); border-color: var(--navy); }
.node.edge .h { color: var(--paper); }
.node.edge .sub { color: var(--mist); }
.node.edge .tag { color: var(--orange); }
.node.short { min-height: 0; padding: 12px 13px; }
.node .owner { font-family: 'JetBrains Mono', monospace; font-size: 15px; font-weight: 600;
  color: var(--blue); margin: 0 0 4px; }
.node.edge .owner { color: var(--orange); }
.node.shared { background: #D3D9DF; border-color: #D3D9DF; }
.node.shared .owner { color: var(--ink); }
.node.vpn { border: 2px solid var(--orange); }
.node.vpn .tag { color: var(--orange-dk); }
.node.dk { background: var(--navy2); border-color: var(--orange); }
.node.dk.cool { border-color: var(--blue); }
.node.dk.cool .tag { color: var(--mist); }
.threatrow { display: flex; flex-direction: row; gap: 51px; margin-top: 18px; }
.threat { flex: 1; min-width: 0; border-top: 3px solid var(--orange); padding-top: 9px; }
.threat .tnum { font-family: 'JetBrains Mono', monospace; font-size: 14px; font-weight: 600;
  color: var(--orange-dk); margin: 0 0 4px; }
.threat .ttext { font-size: 16px; line-height: 1.35; color: var(--ink); }
.rowtitle { font-family: 'Space Grotesk', 'DejaVu Sans', Arial, sans-serif; font-weight: 700;
  font-size: 20px; color: var(--ink); display: block; margin: 0 0 10px; }
.rowtitle.second { margin-top: 24px; }
.legend { display: flex; flex-direction: row; gap: 32px; margin-top: 22px; }
.lg { display: flex; flex-direction: row; gap: 10px; align-items: center; color: var(--ink); }
.sw { display: inline-block; width: 27px; height: 19px; border-radius: 5px; box-sizing: border-box; }
.sw.you { background: var(--navy); }
.sw.shared { background: #D3D9DF; }
.sw.vendor { background: var(--card); border: 1.5px solid var(--blue); }

/* tables (Markdown tables, wrapped in a div) */
.tbl table { display: table; width: 100%; border-collapse: collapse; margin: 0; font-size: 16px; }
.tbl tr, .tbl tbody tr:nth-child(odd), .tbl tbody tr:nth-child(even) { background: transparent; }
.tbl th { font-family: 'Space Grotesk', 'DejaVu Sans', Arial, sans-serif; font-size: 17px;
  font-weight: 700; text-align: left; padding: 8px 13px; background: var(--navy);
  color: var(--paper); border: 0; }
.tbl td { font-size: 16px; line-height: 1.35; padding: 9px 13px; border: 0;
  border-bottom: 1.5px solid var(--line); vertical-align: top; color: var(--ink); background: transparent; }
.tbl td:first-child { font-family: 'Space Grotesk', 'DejaVu Sans', Arial, sans-serif;
  font-weight: 700; width: 200px; }
.tbl.tight td { padding: 5px 13px; }
.tbl.tight th { padding: 6px 13px; }
.tbl.tight td:first-child { font-family: 'JetBrains Mono', monospace; width: 140px; }
.tbl.tight tr:last-child td:first-child { color: var(--orange-dk); }

/* lists */
ul.clean { margin: 0; padding-left: 20px; }
ul.clean li { font-size: 16px; line-height: 1.45; color: var(--body); margin-bottom: 6px; }

/* callout band */
.band { margin-top: 22px; background: var(--navy); border-radius: 10px; padding: 15px 21px;
  display: flex; flex-direction: row; gap: 16px; align-items: center; }
section.dark .band { background: var(--navy2); }
.bandlabel { font-family: 'JetBrains Mono', monospace; font-size: 15px; color: var(--orange);
  font-weight: 600; white-space: nowrap; }
.bandtext { font-size: 16px; color: var(--paper); line-height: 1.4; }

/* layers */
.layer { display: flex; flex-direction: row; align-items: stretch; border-radius: 8px;
  overflow: hidden; background: var(--card); border: 1.5px solid var(--line); }
.layer + .layer { margin-top: 9px; }
.lname { width: 200px; box-sizing: border-box; padding: 11px 16px; background: var(--blue);
  display: flex; align-items: center; }
.lname .h { color: #F4F2EC; margin: 0; }
.lctl { padding: 11px 19px; display: flex; align-items: center; flex: 1; color: var(--ink); }

/* packet */
.packet { display: flex; flex-direction: row; gap: 4px; }
.field { flex: none; box-sizing: border-box; background: var(--card); border: 1.5px solid var(--blue);
  border-radius: 6px; padding: 9px 5px; display: flex; flex-direction: column;
  align-items: center; justify-content: center; height: 88px; }
.field span { display: block; text-align: center; }
.fname { font-family: 'JetBrains Mono', monospace; font-size: 15px; color: var(--ink); font-weight: 600; }
.fbytes { font-size: 15px; color: var(--body); }
.field.sig { background: var(--orange); border-color: var(--orange); }
.field.sig .fname, .field.sig .fbytes { color: var(--navy); }
.field.pay { background: var(--paper2); }
.w80 { width: 80px; } .w87 { width: 87px; } .w93 { width: 93px; }
.w227 { width: 227px; } .w147 { width: 147px; }

/* checklist */
.checks { display: grid; grid-template-columns: 1fr 1fr; gap: 12px 32px; }
.check { display: flex; flex-direction: row; gap: 11px; align-items: flex-start;
  color: var(--ink); font-size: 16px; line-height: 1.4; }
.ck { flex: none; color: var(--blue); font-weight: 700; font-size: 20px; line-height: 1.1; }

/* cover */
.coverrow { display: flex; flex-direction: row; align-items: center; gap: 43px; flex: 1; }
.covertext { flex: 1; }
.covertop { margin-top: 26px; }
.coverrow img { border-radius: 0; }
.coverfoot { color: var(--mist); font-size: 16px; }

/* statement */
.statement { display: block; font-family: 'Space Grotesk', 'DejaVu Sans', Arial, sans-serif;
  font-size: 75px; line-height: 1.04; font-weight: 700; color: var(--navy); max-width: 1000px; }
.statement-sub { display: block; font-size: 20px; color: var(--navy); margin-top: 26px;
  max-width: 870px; line-height: 1.4; }

/* references */
.refs { display: grid; grid-template-columns: 1fr 1fr; gap: 8px 32px; }
.ref { border-left: 3px solid var(--blue); padding: 3px 0 3px 13px; margin-bottom: 8px; }
.rtitle { color: var(--ink); font-weight: 600; line-height: 1.35; }
.rnote { color: var(--body); line-height: 1.35; }

/* scenario */
.split { display: grid; grid-template-columns: 1fr 1fr; gap: 32px; flex: 1; }
.stack { display: flex; flex-direction: column; gap: 13px; }
.card .ink { color: var(--ink); }
.card .ink + .ink { margin-top: 13px; }
</style>

<span class="eyebrow">RPAS · BVLOS · Lesson module</span>

<div class="coverrow">
<div class="covertext">

# Cyber security for internet-linked drone operations

<span class="lede covertop">When the command-and-control link runs over cellular or satellite, the network becomes part of the aircraft.</span>

</div>

![w:280](assets/signal.svg)

</div>

<span class="mono coverfoot">CARs Part IX · Standard 922 · DJI Dock · ArduPilot + Rpanion-server</span>

---

<span class="eyebrow">Lesson outcomes</span>

## By the end of this lesson, students can

<div class="grid2 fill">
<div class="card"><span class="tag">01 · Map</span><span class="h">Trace the full remote C2 path</span><span class="txt">Name every component, data flow and trust boundary between the pilot’s browser and the autopilot.</span></div>
<div class="card"><span class="tag">02 · Assess</span><span class="h">Link threats to the regulations</span><span class="txt">Show where a cyber event lands in CARs Part IX, Standard 922 and the RPOC operations manual.</span></div>
<div class="card"><span class="tag">03 · Configure</span><span class="h">Apply layered controls</span><span class="txt">Choose access, encryption, update and lost-link settings for a DJI Dock or ArduPilot + Rpanion setup.</span></div>
<div class="card"><span class="tag">04 · Respond</span><span class="h">Fly first, then investigate</span><span class="txt">Run a suspected-compromise drill: stabilize the aircraft, contain, preserve logs and report.</span></div>
</div>

---

<span class="eyebrow">Key terms</span>

## Four attacks every remote pilot should recognize

<div class="grid2 fill">
<div class="card"><span class="tag">Jamming · radio</span><span class="h">Drowning out a signal</span><span class="txt">Transmitting radio noise on the same frequency so the receiver can’t pick out the real signal. It can hit the C2 link, video or GNSS.</span><span class="effect"><strong>Effect:</strong> lost link or lost navigation</span></div>
<div class="card"><span class="tag">Spoofing · radio or network</span><span class="h">Faking a trusted source</span><span class="txt">Sending false signals or messages that the receiver accepts as genuine: fake GNSS positions, or MAVLink commands with a forged system ID.</span><span class="effect"><strong>Effect:</strong> the aircraft acts on false information</span></div>
<div class="card"><span class="tag">Phishing · people</span><span class="h">Tricking a person</span><span class="txt">A fake email, text or login page that gets someone to hand over a password or install malware.</span><span class="effect"><strong>Effect:</strong> an attacker logs in as the pilot</span></div>
<div class="card"><span class="tag">DDoS · network</span><span class="h">Flooding a service</span><span class="txt">A distributed denial-of-service attack uses many compromised devices to flood a server or network with traffic.</span><span class="effect"><strong>Effect:</strong> the cloud platform or VPN server can’t be reached</span></div>
</div>

---

<!-- _class: alt -->

<span class="eyebrow">Reference architecture</span>

## The C2 link is now a chain of systems

<span class="lede">A remote pilot depends on every hop. A failure or compromise at any one of them can become a flight-safety event.</span>

<div class="chain">
<div class="node edge"><span class="tag">1</span><span class="h">Remote pilot</span><span class="sub">GCS software or browser, workstation, account</span></div>
<div class="arrow"></div>
<div class="node"><span class="tag">2</span><span class="h">Internet</span><span class="sub">Vendor cloud, self-hosted server or VPN</span></div>
<div class="arrow"></div>
<div class="node"><span class="tag">3</span><span class="h">Carrier link</span><span class="sub">Cellular modem or satellite terminal</span></div>
<div class="arrow"></div>
<div class="node"><span class="tag">4</span><span class="h">Remote site</span><span class="sub">Dock, or companion computer running Rpanion</span></div>
<div class="arrow"></div>
<div class="node edge"><span class="tag">5</span><span class="h">Aircraft</span><span class="sub">Flight controller, GNSS, failsafes</span></div>
</div>
<div class="threatrow">
<div class="threat"><span class="tnum">Attack surface</span><span class="ttext">Phishing, weak or shared passwords, malware</span></div>
<div class="threat"><span class="tnum">Attack surface</span><span class="ttext">Cloud account takeover, exposed ports</span></div>
<div class="threat"><span class="tnum">Attack surface</span><span class="ttext">Jamming, congestion, SIM or terminal misuse</span></div>
<div class="threat"><span class="tnum">Attack surface</span><span class="ttext">Physical access, default logins, USB ports</span></div>
<div class="threat"><span class="tnum">Attack surface</span><span class="ttext">Unsigned commands, GNSS spoofing, bad firmware</span></div>
</div>

---

<span class="eyebrow">Two ways to build it</span>

## Proprietary versus open-source

<div class="tbl">

| | Proprietary · e.g. DJI Dock | Open-source · e.g. ArduPilot + Rpanion |
|---|---|---|
| Source code | Closed: you rely on the vendor’s security claims and testing | Public: anyone can audit it, attackers included; fixes are public too |
| Link protection | Built in by the vendor; you control accounts and permissions | You configure it: VPN plus MAVLink 2 signing |
| Updates | Vendor-pushed firmware; test before fleet rollout | You decide when to patch the OS, Rpanion, ArduPilot, GCS and modem |
| Data location | May sit in a vendor cloud: check where and for how long | Stays where you put it, protected only as well as you protect it |
| Main risk | Vendor dependence, account takeover, supply-chain trust | Misconfiguration: open ports, default passwords, unsigned MAVLink |

</div>

---

<!-- _class: alt -->

<span class="eyebrow">Who secures what</span>

## The same chain, different owners

<span class="rowtitle">Proprietary · DJI Dock with FlightHub 2</span>

<div class="chain">
<div class="node edge short"><span class="owner">You</span><span class="h">Pilot</span><span class="sub">Browser, laptop, accounts</span></div>
<div class="arrow"></div>
<div class="node short"><span class="owner">Vendor</span><span class="h">Cloud</span><span class="sub">FlightHub 2 servers</span></div>
<div class="arrow"></div>
<div class="node edge short"><span class="owner">You</span><span class="h">Carrier link</span><span class="sub">SIM, plan, site coverage</span></div>
<div class="arrow"></div>
<div class="node shared short"><span class="owner">Shared</span><span class="h">Dock</span><span class="sub">Vendor firmware; your site</span></div>
<div class="arrow"></div>
<div class="node short"><span class="owner">Vendor</span><span class="h">Aircraft</span><span class="sub">Firmware, protocols</span></div>
</div>

<span class="rowtitle second">Open-source · ArduPilot with Rpanion-server</span>

<div class="chain">
<div class="node edge short"><span class="owner">You</span><span class="h">Pilot</span><span class="sub">GCS software, laptop, keys</span></div>
<div class="arrow"></div>
<div class="node edge short"><span class="owner">You</span><span class="h">VPN</span><span class="sub">WireGuard or ZeroTier</span></div>
<div class="arrow"></div>
<div class="node edge short"><span class="owner">You</span><span class="h">Carrier link</span><span class="sub">SIM, plan, site coverage</span></div>
<div class="arrow"></div>
<div class="node edge short"><span class="owner">You</span><span class="h">Companion</span><span class="sub">Rpanion, Linux, modem</span></div>
<div class="arrow"></div>
<div class="node edge short"><span class="owner">You</span><span class="h">Aircraft</span><span class="sub">ArduPilot build, signing</span></div>
</div>
<div class="legend">
<div class="lg"><span class="sw you"></span>You secure it</div>
<div class="lg"><span class="sw shared"></span>Shared</div>
<div class="lg"><span class="sw vendor"></span>Vendor secures it; you verify</div>
</div>

---

<!-- _class: dark -->

<span class="eyebrow">Regulatory frame · CARs Part IX</span>

## Where cyber fits in Part IX

<span class="lede">Part IX has no cyber-security section. Standard 922 sets safety requirements for the C2 link and containment, and they apply whatever causes the failure: equipment fault, interference or attack.</span>

<div class="grid4">
<div class="card"><span class="tag">922.08</span><span class="h">Containment</span><span class="txt">No single failure may take the RPA outside its operational volume.</span></div>
<div class="card hot"><span class="tag">922.09</span><span class="h">C2 link and lost link</span><span class="txt">Loss of control must be remote; the RPA must behave predictably when positive control is lost.</span></div>
<div class="card"><span class="tag">922.11</span><span class="h">Control station design</span><span class="txt">For remote ops, the control station is a workstation, its software and its network.</span></div>
<div class="card"><span class="tag">922.12</span><span class="h">Environmental envelope</span><span class="txt">Includes EMI and HIRF: the only interference item in the standard.</span></div>
</div>
<div class="band"><span class="bandlabel">RPOC</span><span class="bandtext">BVLOS under CAR 901.87 maps to these 922 sections. The operations manual (CAR 901.217(1)) is where your cyber procedures belong.</span></div>

---

<span class="eyebrow">Transport Canada guidance</span>

## What TC guidance says, and where it stops

<div class="grid3">
<div class="card"><span class="tag">AC 901-002 · Issue 2</span><span class="h">RPOC manual development</span><span class="txt">The operations manual template lists Loss of C2, including satellite, cell, repeater or internet links, and fly-away as emergency procedures. It also covers other interference (EME) and handovers between ground stations.</span></div>
<div class="card hot"><span class="tag">AC 903-001</span><span class="h">Operational risk assessment</span><span class="txt">Addresses C2 link protection from interference, but explicitly does not address protecting the ground control station from external malicious interference.</span></div>
<div class="card"><span class="tag">TP 15530</span><span class="h">Level 1 Complex knowledge</span><span class="txt">Pilots must know lost-link recovery, radio, cellular or satellite C2 suitability, latency versus bandwidth, and ISP and power redundancy for internet-based ground stations.</span></div>
</div>
<div class="band"><span class="bandlabel">The gap</span><span class="bandtext">No TC document tells you how to secure the network. Your RPOC procedures and risk assessment have to fill it.</span></div>

---

<!-- _class: alt -->

<span class="eyebrow">Threat landscape</span>

## Six threats to an internet-linked operation

<div class="grid3 fill">
<div class="card"><span class="tag">T1 · Integrity</span><span class="h">Command injection</span><span class="txt">Someone on the network sends commands as if they were the GCS: change mode, upload a mission, disarm.</span></div>
<div class="card"><span class="tag">T2 · Availability</span><span class="h">Link denial</span><span class="txt">Jamming, tower congestion, a dropped satellite terminal or a flooded server cuts C2. Jammers are illegal; report interference to ISED.</span></div>
<div class="card"><span class="tag">T3 · Integrity</span><span class="h">GNSS jamming and spoofing</span><span class="txt">Navigation is lost, or the receiver accepts a false position without the pilot noticing.</span></div>
<div class="card"><span class="tag">T4 · Access</span><span class="h">Account takeover</span><span class="txt">Phished or reused passwords give an outsider the pilot’s cloud or GCS account.</span></div>
<div class="card"><span class="tag">T5 · Access</span><span class="h">Exposed endpoints</span><span class="txt">A companion computer or router on a public IP with default logins and open web pages.</span></div>
<div class="card"><span class="tag">T6 · Confidentiality</span><span class="h">Data leakage</span><span class="txt">Video, imagery, logs and operator location reach people who shouldn’t have them.</span></div>
</div>

---

<span class="eyebrow">ArduPilot deep dive · MAVLink 2</span>

## Inside a MAVLink 2 message

<div class="tbl tight">

| Field | Bytes | What it does | Security meaning |
|---|---|---|---|
| magic | 1 | Start marker: 0xFD for MAVLink 2 | 0xFE means MAVLink 1: no signing |
| len | 1 | Length of the payload, 0 to 255 | None |
| incompat_flags | 1 | 0x01 means a signature is appended | Unknown flag: packet must be discarded |
| compat_flags | 1 | Features a receiver may safely ignore | None |
| seq | 1 | Counter, 0 to 255, then wraps | Gaps show packet loss, not intruders |
| sysid | 1 | Sending vehicle or GCS, 1 to 255 | Trivial to fake without signing |
| compid | 1 | Sending component: autopilot, camera, gimbal | Trivial to fake without signing |
| msgid | 3 | Message type, e.g. HEARTBEAT, COMMAND_LONG | Visible to anyone on the path |
| payload | 0–255 | The data; trailing zero bytes are trimmed | Plain text, never encrypted |
| checksum | 2 | CRC-16/MCRF4XX plus CRC_EXTRA | Detects corruption, not tampering |
| signature | 13 | Link ID, timestamp, 48-bit signature | Proves the sender holds the key |

</div>

---

<span class="eyebrow">ArduPilot deep dive · MAVLink 2 signing</span>

## Signing proves who sent it, not who can read it

<span class="lede">With signing on, a 13-byte signature is appended to every packet. It stops forged and replayed commands. Nothing in the packet is encrypted.</span>

<div class="packet">
<div class="field w80"><span class="fname">magic</span><span class="fbytes">1</span></div>
<div class="field w80"><span class="fname">len</span><span class="fbytes">1</span></div>
<div class="field w80"><span class="fname">flags</span><span class="fbytes">2</span></div>
<div class="field w80"><span class="fname">seq</span><span class="fbytes">1</span></div>
<div class="field w87"><span class="fname">sysid</span><span class="fbytes">1</span></div>
<div class="field w87"><span class="fname">compid</span><span class="fbytes">1</span></div>
<div class="field w93"><span class="fname">msgid</span><span class="fbytes">3</span></div>
<div class="field pay w227"><span class="fname">payload</span><span class="fbytes">0–255 bytes</span></div>
<div class="field w80"><span class="fname">crc</span><span class="fbytes">2</span></div>
<div class="field sig w147"><span class="fname">signature</span><span class="fbytes">13</span></div>
</div>
<div class="grid3 mt">
<div class="card"><span class="tag">Signing does</span><span class="h">Authenticate, block replay</span><span class="txt">A 32-byte shared key and a timestamp. Packets with a bad signature, or more than a minute old, are discarded.</span></div>
<div class="card hot"><span class="tag">Signing does not</span><span class="h">Encrypt anything</span><span class="txt">“This does NOT encrypt the data” (ArduPilot). Telemetry still flows to anyone listening.</span></div>
<div class="card"><span class="tag">In ArduPilot</span><span class="h">Serial MAVLink 2 only</span><span class="txt">USB is always exempt, and any port left on MAVLink 1 is not protected.</span></div>
</div>

---

<!-- _class: alt -->

<span class="eyebrow">ArduPilot deep dive · Encryption</span>

## MAVLink has no built-in encryption

<span class="lede">Encryption is added underneath, on the link that carries MAVLink. Each method protects only the hop it covers.</span>

<div class="chain">
<div class="node edge"><span class="tag">Plain text</span><span class="h">GCS</span><span class="sub">Mission Planner or QGC on the pilot’s laptop</span></div>
<div class="arrow hot"></div>
<div class="node vpn"><span class="tag">Encrypted</span><span class="h">VPN tunnel</span><span class="sub">WireGuard, ZeroTier or IPsec across the internet</span></div>
<div class="arrow hot"></div>
<div class="node edge"><span class="tag">Plain text</span><span class="h">Rpanion</span><span class="sub">Companion computer decrypts and forwards</span></div>
<div class="arrow"></div>
<div class="node"><span class="tag">Plain text</span><span class="h">Serial cable</span><span class="sub">UART link to the flight controller</span></div>
<div class="arrow"></div>
<div class="node edge"><span class="tag">Plain text</span><span class="h">Autopilot</span><span class="sub">ArduPilot reads the raw MAVLink</span></div>
</div>
<div class="grid4 mt">
<div class="card"><span class="tag">Endpoints</span><span class="txt">A hacked laptop or companion computer sees everything in plain text.</span></div>
<div class="card"><span class="tag">Inside the tunnel</span><span class="txt">Any device on the VPN can still send commands. Keep signing on.</span></div>
<div class="card"><span class="tag">Keys</span><span class="txt">VPN and signing keys must be stored, rotated and revoked.</span></div>
<div class="card"><span class="tag">Overhead</span><span class="txt">Extra bytes and reconnect time matter on slow satellite links.</span></div>
</div>

---

<span class="eyebrow">Backhaul</span>

## Cellular and satellite fail in different ways

<div class="grid2 fill">
<div class="card"><span class="tag">Cellular</span><span class="h">Secure the path, survey the coverage</span><ul class="clean"><li>Ask the carrier for a private APN or no public IP address</li><li>Lock the SIM with a PIN; log the modem’s IMEI and SIM</li><li>Coverage at 120 m differs from coverage on the ground</li><li>Tower handoffs and congestion cause latency spikes</li></ul></div>
<div class="card"><span class="tag">Satellite</span><span class="h">Plan around NAT, sky view and latency</span><ul class="clean"><li>LEO terminals usually sit behind carrier NAT: use a VPN, not port forwarding</li><li>Protect the terminal’s account and admin app with MFA</li><li>Obstructions, snow and power loss drop the link</li><li>Geostationary links add latency: check control response</li></ul></div>
</div>
<div class="band"><span class="bandlabel">Rule</span><span class="bandtext">Know the latency, bandwidth, packet loss and jitter limits that trigger your lost-link procedure, and test them before the operation.</span></div>

---

<span class="eyebrow">Identity and access</span>

## Every role gets only the permissions it needs

<div class="tbl">

| Action | Pilot | Maintainer | Administrator |
|---|---|---|---|
| View status and video | Yes | Yes | Yes |
| Upload or change a mission | Yes | No | No |
| Arm and launch | Yes | No | No |
| Change failsafe settings | No | Yes, after approval | No |
| Install firmware and software | No | Yes, after approval | No |
| Manage accounts and keys | No | No | Yes |

</div>

<div class="band"><span class="bandlabel">Minimum</span><span class="bandtext">Unique accounts, multi-factor authentication, no shared logins, and accounts removed the day someone leaves.</span></div>

---

<!-- _class: alt -->

<span class="eyebrow">Defence in depth</span>

## No single control protects the operation

<div class="layer"><div class="lname"><span class="h">Physical</span></div><div class="lctl">Locked dock enclosure and cabinet, protected modem and SIM, covered USB and Ethernet ports, tamper alerts</div></div>
<div class="layer"><div class="lname"><span class="h">Device</span></div><div class="lctl">Changed default passwords, unused services off, current firmware from approved sources</div></div>
<div class="layer"><div class="lname"><span class="h">Network</span></div><div class="lctl">VPN for all C2 and video, no open inbound ports, private APN, separate network from office IT</div></div>
<div class="layer"><div class="lname"><span class="h">Protocol</span></div><div class="lctl">MAVLink 2 signing, encrypted transport, GNSS cross-checks on the autopilot</div></div>
<div class="layer"><div class="lname"><span class="h">Account</span></div><div class="lctl">Unique users, MFA, least privilege, prompt removal of departed staff</div></div>
<div class="layer"><div class="lname"><span class="h">Operations</span></div><div class="lctl">Pre-flight cyber check, tested lost-link behaviour, logs kept, incident drills</div></div>

---

<span class="eyebrow">Configuration control</span>

## Every update changes the declared system

<div class="chain">
<div class="node"><span class="tag">1</span><span class="h">Source</span><span class="sub">Approved vendor or project release only</span></div>
<div class="arrow"></div>
<div class="node"><span class="tag">2</span><span class="h">Verify</span><span class="sub">Check version and release notes</span></div>
<div class="arrow"></div>
<div class="node"><span class="tag">3</span><span class="h">Test</span><span class="sub">Bench or simulator, failsafes included</span></div>
<div class="arrow"></div>
<div class="node"><span class="tag">4</span><span class="h">Approve</span><span class="sub">Sign-off per the maintenance control manual</span></div>
<div class="arrow"></div>
<div class="node edge"><span class="tag">5</span><span class="h">Record</span><span class="sub">Log versions; confirm settings after the update</span></div>
</div>
<div class="grid3 mt">
<div class="card"><span class="tag">Avoid</span><span class="txt">Unofficial firmware, unknown plugins and scripts on the companion computer</span></div>
<div class="card"><span class="tag">Prepare</span><span class="txt">A backup of parameters and a tested rollback method</span></div>
<div class="card"><span class="tag">Confirm</span><span class="txt">Lost-link action, geofence, RTH altitude and failsafe timers after every update</span></div>
</div>

---

<!-- _class: dark -->

<span class="eyebrow">Incident response</span>

## Fly the aircraft first, investigate second

<div class="chain">
<div class="node edge dk"><span class="tag">1</span><span class="h">Detect</span><span class="sub">Unexpected mode change, unknown GCS, login alert, GNSS jump</span></div>
<div class="arrow hot"></div>
<div class="node edge dk"><span class="tag">2</span><span class="h">Stabilize</span><span class="sub">Run the approved Loss of C2 procedure; land, RTH or terminate</span></div>
<div class="arrow hot"></div>
<div class="node edge dk cool"><span class="tag">3</span><span class="h">Notify</span><span class="sub">ATS as Part IX requires for a fly-away; then your chain of command</span></div>
<div class="arrow"></div>
<div class="node edge dk cool"><span class="tag">4</span><span class="h">Contain</span><span class="sub">Disable accounts, revoke VPN keys, isolate the site</span></div>
<div class="arrow"></div>
<div class="node edge dk cool"><span class="tag">5</span><span class="h">Preserve</span><span class="sub">Keep flight logs, GCS and server logs before anything is reset</span></div>
</div>
<div class="band mt"><span class="bandlabel">Return to service</span><span class="bandtext">Only after system integrity is confirmed and flight-critical settings are verified against the declared configuration.</span></div>

---

<span class="eyebrow">Pre-flight</span>

## A cyber check for every remote operation

<div class="checks">
<div class="check"><span class="ck">✓</span><span><strong>Accounts:</strong> only current crew can log in; MFA on</span></div>
<div class="check"><span class="ck">✓</span><span><strong>Link:</strong> VPN up, no unknown peers or extra ground stations</span></div>
<div class="check"><span class="ck">✓</span><span><strong>Versions:</strong> firmware and software match the approved list</span></div>
<div class="check"><span class="ck">✓</span><span><strong>Signing:</strong> MAVLink 2 signing active (ArduPilot)</span></div>
<div class="check"><span class="ck">✓</span><span><strong>Failsafes:</strong> lost-link action, timers and RTH altitude verified</span></div>
<div class="check"><span class="ck">✓</span><span><strong>Geofence:</strong> matches the operational volume and landing areas</span></div>
<div class="check"><span class="ck">✓</span><span><strong>Link quality:</strong> latency and signal within limits at the site</span></div>
<div class="check"><span class="ck">✓</span><span><strong>Backup path:</strong> second carrier or satellite tested; UPS on</span></div>
<div class="check"><span class="ck">✓</span><span><strong>Site:</strong> dock and cabinet locked; no tamper alerts</span></div>
<div class="check"><span class="ck">✓</span><span><strong>GNSS:</strong> satellite count and accuracy normal; no NOTAMs for interference</span></div>
</div>

---

<!-- _class: alt -->

<span class="eyebrow">Tabletop exercise</span>

## The second ground station

<div class="split">
<div class="card"><span class="tag">Scenario</span><span class="ink">A docked ArduPilot quadcopter is on a BVLOS pipeline inspection in northern Alberta, under an RPOC. Backhaul is cellular with satellite backup.</span><span class="ink">Twelve minutes in, your GCS shows a second ground station on the link. Seconds later the flight mode changes from AUTO to GUIDED. Video is still streaming.</span></div>
<div class="stack">
<div class="card"><span class="tag">Q1 · Now</span><span class="txt">What is your immediate flight action, and which manual procedure do you use?</span></div>
<div class="card"><span class="tag">Q2 · Next hour</span><span class="txt">Who do you notify, and what do you preserve before anyone reboots the dock?</span></div>
<div class="card"><span class="tag">Q3 · Root cause</span><span class="txt">Which layer failed, and which single control would have stopped it?</span></div>
</div>
</div>

---

<!-- _class: accent -->
<!-- _paginate: false -->

<span class="statement">A compromised link is a lost link.</span>
<span class="statement-sub">Plan, train and assure for both. Under Part IX, the aircraft’s predictable lost-link behaviour is your last line of cyber defence.</span>

---

<span class="eyebrow">References</span>

## Sources for this lesson

<div class="refs">
<div class="ref"><span class="rtitle">CARs Part IX (SOR/96-433), incl. 901.87, 901.217, 901.221</span><span class="rnote">Justice Laws, consolidated regulations</span></div>
<div class="ref"><span class="rtitle">Standard 922: RPAS Safety Assurance</span><span class="rnote">922.08 to 922.12</span></div>
<div class="ref"><span class="rtitle">AC 901-002, Issue 2: RPOC manual development</span><span class="rnote">Transport Canada, November 2025</span></div>
<div class="ref"><span class="rtitle">AC 903-001: RPAS Operational Risk Assessment</span><span class="rnote">Transport Canada, Issue 2</span></div>
<div class="ref"><span class="rtitle">TP 15530: Knowledge requirements, Level 1 Complex</span><span class="rnote">Section 2, data and C2 links</span></div>
<div class="ref"><span class="rtitle">2025 summary of changes to Canada’s drone regulations</span><span class="rnote">Transport Canada, tc.canada.ca</span></div>
<div class="ref"><span class="rtitle">ITSAP.00.143: Cyber security considerations for drone use</span><span class="rnote">Canadian Centre for Cyber Security, 2026</span></div>
<div class="ref"><span class="rtitle">Radiocommunication Act; Criminal Code; PIPEDA</span><span class="rnote">Justice Laws Website</span></div>
</div>
