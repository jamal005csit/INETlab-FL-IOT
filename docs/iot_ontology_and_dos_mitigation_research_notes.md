# IoT Ontology and DoS Mitigation for a Planner-Executor-Verifier Agent

> **Short Answer:** An ontology isn't required to detect or classify attacks, but it can help the agent choose and check a response. The agent can mitigate many DoS attacks if it controls a gateway or SDN controller. Federated learning (FL) alone blocks nothing.
>
> **Scope Verdict:** Your saved scope is FL, IoT security, and AI attack detection and classification. It didn't mention an ontology, so my verdict on that is a recommendation.

---

## Part 1: IoT Ontology

**What it is:** A formal, machine-readable map of concepts (device, vulnerability, threat, countermeasure), the relations between them, and logical rules. It gives a structured, semantic representation of entities such as IoT devices.

**Example:**
`Camera01 → exposedTo → SYNFlood → mitigatedBy → RateLimit → enforcedAt → Gateway01`

### Literature Overview

| Ontology | Conclusion | Limit |
| :--- | :--- | :--- |
| **IoTSec** (Mozzaquatro et al., 2018) | Its framework monitors at run time, classifies threats and vulnerabilities, and acts on the environment | Validated through an ontology assessment and an industrial case study; the abstract mentions no FL |
| **IoT ontology gap review** | Covers using security concepts with the W3C SSN sensor ontology, among other ontologies | Existing ones did not consider IoT devices' limited computing power |
| **IIoT ontology systematic review** | No standardized ontology covers goal-oriented security modelling at both design and run time | Focused on industrial IoT |

### Is It Used in Your Problem?

| Component | Need an ontology? |
| :--- | :--- |
| **FL detection and classification** | **No.** It learns from traffic features |
| **Planner** | **Useful:** maps attack and device to allowed actions |
| **Executor** | **No.** It runs a command or API call |
| **Verifier** | **Useful:** rejects actions that break rules, such as isolating a critical device |

For a first prototype, I'd use a small JSON action catalogue. Add an ontology only if it's a research contribution you will test (with vs. without).

---

## Part 2: Can the Agent Stop a DoS Attack?

**Yes, with limits.** It usually reacts after some malicious traffic has arrived.

### Evidence
* **FL with blocking:** in a 2023 botnet model, the FL server asks a fog orchestrator to push rules to IoT devices so they block anomalous traffic at its source.
* **LLM agents:** ASPO shows a DoS trace that segments suspicious traffic, then blocks malicious sources. Agents only propose; a deterministic core decides what runs.
* **Its limits:** it replayed traffic and used true labels instead of a detector. Median latency was about 22 seconds, and the safety gate rejected 496 of 500 plans, falling back to a baseline. FL isn't part of its evaluated system.
* **Verification:** APIOT applied an `iptables` drop rule, then replayed the attack to verify it. It targets bare-metal industrial devices.

### Proposed Design

| Step | Stage | Action |
| :--- | :--- | :--- |
| 1 | **Detect** | FL-trained model on the gateway outputs attack type, source, target and confidence |
| 2 | **Plan** | Choose from: rate-limit, block source, isolate device, escalate |
| 3 | **Pre-verify** | Check allowlist, confidence, device criticality, rule expiry |
| 4 | **Execute** | Apply the rule at the gateway or SDN switch |
| 5 | **Post-verify** | Attack traffic down? Device reachable? Normal traffic passing? |
| 6 | **Recover** | Roll back, try a stronger action, or alert a human |

Put an immediate rule-based rate limit before the LLM, so the device isn't waiting for the planner.

### Example: SYN Flood on a Camera (`192.168.1.20`)

For a Linux gateway that forwards the camera's traffic, with `ipset` installed. Thresholds and addresses are illustrative; test in a lab.

```bash
# 1. Immediate containment: limit new connections per source
iptables -I FORWARD -d 192.168.1.20 -p tcp --syn \
  -m hashlimit --hashlimit-name cam_syn --hashlimit-mode srcip \
  --hashlimit-above 20/second --hashlimit-burst 40 -j DROP

# 2. Block a confirmed attacker for 5 minutes
ipset create blocklist hash:ip timeout 300
iptables -I FORWARD -d 192.168.1.20 -m set --match-set blocklist src -j DROP
ipset add blocklist 203.0.113.50

# 3. Verify that the rules are matching
iptables -L FORWARD -v -n

# 4. Roll back
iptables -D FORWARD -d 192.168.1.20 -m set --match-set blocklist src -j DROP
```

### Attack Scenarios & Responses

| Case | Response |
| :--- | :--- |
| **One real source** | Block it temporarily |
| **Many or spoofed sources** | Limit per destination and use SYN protection; some legitimate traffic may suffer |
| **Your device is the attacker** | Quarantine it or restrict its outbound traffic |
| **Uplink saturated** | Ask the ISP or upstream provider; a local rule is too late |
| **Radio jamming** | A firewall can't block it; locate the source or change channel if possible |

---

## Research Gaps and Possible Solutions

| Gap | Possible Solution |
| :--- | :--- |
| Detection and response are tested separately (as in ASPO) | Evaluate FL detector and agent end to end |
| Slow LLM response | Fast rules first, LLM for follow-up; try a local small model |
| False positives block real devices | Confidence thresholds, expiring rules, rollback |
| Injection into the planner can corrupt downstream steps | Deterministic verifier, not only another LLM |
| Poisoned FL clients | Robust aggregation; FL-NDR rolls back the model and blocks the compromised domain |

**Candidate Contribution:** FL detection plus a planner-executor-verifier response, measured on detection F1, time to mitigate, legitimate traffic lost and unsafe actions rejected. My searches didn't surface this exact combination with live blocking, but that doesn't prove novelty.

**Next Step:** Simulate one gateway, one device and a SYN flood in an isolated lab, starting without the LLM to get a baseline.