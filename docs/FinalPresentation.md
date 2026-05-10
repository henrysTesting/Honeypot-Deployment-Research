# Final Presentation, Summary

**University of Maryland, HACS202**
**Authors:** W.C., N.C., H.N., E.G.

> Slide-by-slide summary of the final presentation. The original `.pptx` is preserved alongside this file for full layout and figures.

---

## Slide 1, Title

**Final Presentation:** Analyzing Attackers' Command Behavior in Honeypots Based on Privilege Levels

---

## Slide 2, Original Concept

**Research Question:** How does access level influence the duration of time attackers engage with honeypots? Do attackers exhibit different behaviors depending on access level? Are there correlations between attack type and access level?

**Original Hypothesis:** When the honeypot is deployed, an attacker with high-privilege access will spend more time on the system in an attempt to elevate their privileges further.

---

## Slide 3, Reasoning for Pivoting

We pivoted the research topic because:

- `auth.log` was overwritten before full extraction, costing us early data.
- Insufficient data was collected to address the original hypothesis.
- More interesting data became available once the MITM module was properly implemented.

---

## Slide 4, What Changed

- **Guest username** changed to `ftpuser` (was the most-attempted username in our own logs).
- **Password** changed to `1234`.
- **Guest container** given execute permissions on certain files to increase attacker engagement.
- **Admin container** given root access.
- **Data-collection window:** November 20–30.

---

## Slide 5, New Research Questions

- How does access level influence the **type of commands** an attacker uses?
- Do attackers exhibit different behaviors depending on access level?
- Are there correlations between the type of attack and the access level granted?

---

## Slide 6, New Hypothesis

> Based on the permissions established in our containers (admin, user, guest), attackers will attempt privilege-escalation commands, such as installing packages, `chmod`, and `sudo -l`, most in the **guest** container, then **user**, then **admin**.

---

## Slide 7, Data Extraction (Commands)

Per-container most-frequent commands:

- **Admin** & **User**: `apt`, `/ip cloud print`, `uname -a`, `uname -s -v -n -r -m`
- **Guest**: similar profile, but with `cd ~; chattr -ia .ssh; lockr -ia .ssh` more visible

**Notes on what attackers were trying to do:**

- `apt`, identify the Linux distribution and release version (since `apt` is tied to the system's package manager); allows the attacker to tailor follow-up actions.
- `cd ~`, change directory to root for privilege-escalation prep.
- `uname -s -v -n -r -m`, operating system, kernel version, host name, release version, architecture.
- `chattr -ia .ssh`, remove restrictions on the `.ssh` directory to manipulate it freely.

---

## Slide 8, Statistical Test (Chi-Square)

- **Null hypothesis:** the distribution of commands executed in each container is the same.
- **Result:** p-value < 0.05 (specifically **p = 0.0188**) → **reject** the null.
- **Interpretation:** command-usage distributions are not the same across containers.

---

## Slide 9, Data Extraction (Geographic)

Countries that performed commands on Admin, User, Guest, joined with the commands they ran.

---

## Slide 10, Interesting Findings (IP Origins)

Country of origin of successful logins per container:

1. **Russia**
2. **Germany**
3. **United States**

---

## Slide 11, Findings: IP Locations

Visualized geographic distribution of attacker IP origins (see source `.pptx`).

---

## Slide 12, Conclusion

- Due to limitations, we could not find significant data for the original research question; the null was rejected for the revised one.
- Given the bot-dominated traffic, we conclude that **permissions did not meaningfully influence the commands attackers ran**.
- IP-origin analysis: most attacks came from **Russia**, then **Germany**, then **United States**.

**Future research:**

- Deploy honeypots designed to attract human attackers and collect that data.
- Analyze trends in IP-address geolocation for cybersecurity and fraud detection.
- Study long-term engagement: persistence and time spent over extended periods.

---

## Slide 13, Reflection

- Honeypot deployment requires careful planning and consideration.
- The lifecycle must be defined concisely and accurately up front.
- Read-only permissions across all files can render the system inaccessible, including to the operator.

**Commands worth highlighting for future work:**

- `cat /etc/passwd`, list all users on the system.
- `cat /etc/sudoers`, check sudo configuration (if readable).
- `chmod`, `sudo -l`, `sudo su`, privilege-related commands worth instrumenting.

---

## Slide 14, Q&A
