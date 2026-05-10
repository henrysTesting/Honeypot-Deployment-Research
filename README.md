# LXC SSH Honeypot: Privilege-Level Attacker Behavior Study

A 10-day SSH honeypot study on a university network, using three Linux containers configured at different privilege levels (admin / user / guest) to capture and analyze real attacker behavior. Built and deployed for HACS202 at the University of Maryland.

## Disclaimer

This was an academic group project conducted on infrastructure provided and authorized by the University of Maryland's HACS202 course. The honeypots were deployed on UMD-assigned public IPs for a fixed observation window in November 2024 and have since been decommissioned. No third-party systems were accessed and no unauthorized testing was performed. UMD-assigned public IPs have been redacted in this public version. Teammates are credited by initials. Synthetic dummy users (clearly fake names and randomly generated credentials, used only as bait inside the honeypots) have been omitted from this public version.

---

## Project at a Glance

| | |
|---|---|
| **What** | SSH honeypot lab with 3 LXC containers at different privilege tiers |
| **Where** | University of Maryland network (course-provided public IPs) |
| **When** | Fall 2024 (observation window Nov 20–30, 2024) |
| **Why** | Test whether attacker time-on-system and command behavior change with the privilege level of the compromised account |
| **Result** | **1,017 logged events**, mostly bot-driven. Original hypothesis on time-on-system was inconclusive (data lost early on). Pivoted hypothesis on command distribution was rejected (p = 0.0188 chi-square; distributions differed, but **not** in a privilege-escalation pattern). |

---

## Skills Demonstrated

- **Linux containerization:** LXC container build, snapshot/restore lifecycle, network isolation with internal/external IP mapping
- **Honeypot design:** privilege-tiered account model, intentional weak-credential vulnerability, lifecycle management with snapshot rollback
- **SSH MITM logging module:** course-provided Node.js interception module configured per-container to capture authentication attempts, connection metadata, and post-login commands
- **Log analysis:** `auth.log` parsing, session-time extraction, command-frequency analysis using `grep`, `awk`, `cut`, `sort`, `uniq -c`
- **GeoIP analysis:** attacker IP enrichment to identify country-of-origin distributions
- **Statistical testing:** chi-square test of independence on command distributions across privilege tiers (p = 0.0188)
- **Adapting to failure:** pivoted research question and hypothesis after early data loss; documented why
- **Technical writing & presentation:** design proposal, final report, slide deck for a non-technical audience

---

## Project Structure

| File | Description |
|------|-------------|
| [`docs/FinalReport.md`](docs/FinalReport.md) | Final research report: methodology, findings, statistical analysis, and conclusions |
| [`docs/DesignProposal.md`](docs/DesignProposal.md) | Initial experimental design: research question, hypothesis, variables, and lifecycle plan |
| [`docs/Assignment1-ResearchDesign.md`](docs/Assignment1-ResearchDesign.md) | Literature review of two foundational honeypot papers (warning-banner & surveillance-banner studies) |
| [`docs/Commands.md`](docs/Commands.md) | Operational reference: actual LXC, MITM, and analysis commands used during the experiment |
| [`docs/FinalPresentation.md`](docs/FinalPresentation.md) | Slide-by-slide summary of the final presentation |
| [`images/`](images/) | Charts, geographic map, lifecycle diagram, and chi-square table |

> Original `.docx` and `.pptx` files are available on request.

---

## Architecture

Three LXC containers, each with a unique internal IP and a NAT-mapped public IP, exposing SSH for attacker traffic. A Node.js MITM logging module sat in front of each container's SSH service to capture authentication and session activity.

![Honeypot lifecycle](images/honeypot_lifecycle.png)

```
                  Internet
                     │
                     ▼
        ┌────────────────────────┐
        │   Course MITM Module   │  ← logs auth attempts + session commands
        │      (per-container)   │
        └────────────┬───────────┘
                     │
       ┌─────────────┼──────────────┐
       ▼             ▼              ▼
   ┌───────┐     ┌───────┐      ┌───────┐
   │ ADMIN │     │ USER  │      │ GUEST │   ← LXC containers
   │ root  │     │ rw    │      │ ro    │
   └───────┘     └───────┘      └───────┘
```

**Treatment per container:**

| Container | Privileges | Intent |
|-----------|------------|--------|
| **Admin** | Read / write / execute / root | High-value target. Measures attacker time-on-system given full control. |
| **User** | Read / write | Standard account. Measures behavior with moderate access. |
| **Guest** | Read-only, restricted | Forces attacker to escalate to do anything meaningful |

> **What is "MITM" in this project?** The course framework refers to its SSH logging/interception module as "MITM." It is a controlled instrument that records authentication attempts and session commands inside the honeypot. It is **not** cryptographic man-in-the-middle interception of external traffic.

---

## Key Findings

### 1. Most successful logins came from a small set of countries

![Geographic distribution of successful-login IPs](images/figure1_geographic_map.png)

| Container | Top origin | 2nd | 3rd |
|-----------|------------|-----|-----|
| Admin | Russia | Germany | Korea |
| User | Russia | Germany | Korea |
| Guest | Russia | Bulgaria / Germany / Korea / U.S. (tied, low n) | n/a |
| **Overall** | **Russia** | **Germany** | **United States** |

![IP origins across all containers](images/graph5_ip_origins_all.png)

### 2. Command distributions differed across containers (but not via privilege escalation)

A chi-square test on command frequency across the three containers returned **p = 0.0188**, rejecting the null that distributions were equal. However, *no privilege-escalation commands were observed in any container*. The differences were driven by which automated reconnaissance commands a given bot ran on a given session.

![Chi-square observed/expected/p-value table](images/figure2_chisquare_table.png)

![Commands across all containers](images/graph1_commands_all_containers.png)

| Command (selected) | Admin | User | Guest |
|--------------------|-------|------|-------|
| `/ip cloud print` | 37 | 34 | 0 |
| `uname -s -v -n -r -m` | high | high | high |
| `apt` | high | high | low |
| `cd ~; chattr -ia .ssh; lockr -ia .ssh` | low | low | observed |

### 3. Attackers were almost entirely bots

This was the most useful finding. Despite 1,017 captured events, the command sets were nearly identical across privilege tiers. That is strong evidence the activity was scripted reconnaissance rather than human attackers reacting to access level. This drove the hypothesis rejection and shaped the "future research" recommendations.

---

## Pivots & Limitations (Honest Section)

- **Early data loss.** The original `auth.log`-based capture was overwritten before full extraction. We rebuilt around the MITM module's per-session logs.
- **Zero successful logins on the user container** with the original credentials (`User` / `pass0000`). We changed credentials to ones we observed being attempted in our own logs (`guestftp` / `1234`). That decision is itself a small piece of empirical methodology.
- **Bot-dominated traffic.** With ~10 days of capture on a university network, the population of attackers was almost entirely automated. The original hypothesis (time-on-system varies with privilege) requires human attackers to test meaningfully.
- **Hypothesis rejected.** The pivoted hypothesis (that privilege-escalation attempts would be most frequent in the guest container) was not supported. Bots ran roughly the same reconnaissance regardless of what they had access to.

---

## Future Work

- Run honeypots over a longer window (months, not days) to attract human attackers.
- Correlate IP-geolocation with command profiles for fraud-detection use cases.
- Study persistence: long-term engagement, repeat visits, and time-spent trends.

---

## Authorship & Course Context

- **Group D:** **H.N. (this portfolio)**, W.C., N.C., E.G.
- **University of Maryland: HACS202**, Fall 2024
- **Course instructor:** [Course instructor]

*Author of this portfolio writeup: Henry Nguyen. Academic project, December 2024.*
