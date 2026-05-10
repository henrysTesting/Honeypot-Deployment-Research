# Honeypot Design Proposal

**University of Maryland, HACS202**
**Group D:** W.C., N.C., H.N., E.G.
**Course Instructor:** [Professor]
**Date:** October 7, 2024

---

## Research Question

### Introduction

A honeypot represents itself on the internet as a potential target, usually a server or other high-value asset, to gather information and notify defenders of any unauthorized access attempts (Lutkevich, 2021). It traps the attacker so that defenders can observe their tactics. This project provides hands-on experience with honeypot setup, deployment, and analysis.

### Literature Review

None of our team had prior experience with honeypot projects. As a first hands-on build, we collected several sources for reference:

- **Gubbels (2002)**, *Hands in the Honeypot.* Reviews LaBrea and Honeyd setup, useful commands (`-v`, `-r`, `-R`, `-p`), advantages/disadvantages, and ethical considerations.
- **Kelly & Gan (2014)**, *Analysis of Attacks Using a Honeypot.* Explains low- vs high-interaction honeypots and shows a Dionaea deployment with detailed reasoning for software choices and data collection. Most observed attacks targeted Port 22.
- **Prince et al. (2005)**, *Project Honey Pot* analysis of email-harvesting spammers. Used MaxMind GeoIP for geographic analysis.
- **Mahmoud & Pederson**, *Deploying a University Honeypot.* Compares LIHP/MIHP/HIHP across Cowrie, Dionaea, Heralding, Rdpy, Mailoney over 30 days.
- **Sobesto (2015)**, *Empirical Studies Based on Honeypots for Characterizing Attackers Behavior.* Examines impact of warning banners and other independent variables.

### Limits of Prior Research

The literature did not clearly establish which factors drive successful information gathering. Our team identified several candidate factors: type of honeypot interaction (low/medium/high), degree of realism, network traffic patterns, vulnerabilities, and **level of access** (admin, user, guest). Other than Sobesto's study, the reviewed papers did not examine which factors contribute to a successful deployment.

### Research Question

> **Does the amount of access an attacker has (admin, user, guest) impact the amount of time the attacker spends on the server?**

### Hypothesis

If the attacker has **higher privilege access** in the system, they will spend more time on the system.

### Contributions

The goal of this experiment is to form an in-depth understanding of how server privileges impact an attacker's time and effort. If the hypothesis is correct, requiring higher permissions in a server may result in attacker disinterest, informing defensive design choices.

---

## Data Set

We will collect data on the **time** an attacker spends in our system and the **commands** they attempt. This lets us gauge attacker success/failure and persistence.

### Containers

| Container | Username | Password | IP |
|-----------|----------|----------|----|
| Admin | `Admin` | `pass0000` | `128.8.238.XXX` |
| User | `User` | `pass0000` | `128.8.238.XXX` |
| Jail (Guest) | `Jail` | `pass0000` | `128.8.238.XXX` |

> Note: IPs redacted in this public version. UMD-assigned public IPs were used for the duration of the experiment.

---

## Linking Research to the Honeypot Experiment

A honeypot is essential to gather realistic data on attacker behavior without risking damage to a real system. Our research question, how time-on-server varies with permitted privilege, requires real attacker traffic against differentiated environments, which a controlled honeypot is well-suited to provide.

---

## Experimental Design

### Independent Variables

- **Account type / permissions** (admin / user / jail), held constant per honeypot to isolate the effect of privilege level.
- **Time of deployment**, 12 hours per attacker session, sufficient time given that an 8-character password can be cracked in minutes to hours.
- **Username and password**, kept consistent across accounts to maintain equal entry difficulty.

### Levels of the Independent Variable

- **Administrator**, high privilege, simulating a system administrator account; "the goal" account for any attacker.
- **User**, standard privileges, allowing system exploration.
- **Jail (Guest)**, low privileges, restricted access; the attacker must escalate to expand their reach.

### Dependent Variables

We will measure:

1. Time spent in the system by the attacker
2. Number of login attempts
3. Commands executed by the attacker

### Dependent-Variable Metrics (time-on-system)

| Metric | Range | Expected behavior |
|--------|-------|-------------------|
| Low | 0–4 hours | Initial reconnaissance, surveying the system |
| Medium | 4–8 hours | Command execution, attempted privilege escalation |
| High | 8–12 hours | High commitment, likely using the host as a base for further attacks |

### Treatments

| Container | Privileges | Goal |
|-----------|-----------|------|
| Administrator | Read / Write / Execute / + | Measure attacker time given access to critical data |
| User | Read / Write | Measure attacker time given access without ability to alter system settings |
| Jail | Read only, restricted directories | Measure attacker time given minimal access |

### Constants

- **Environment**, Linux virtual environment, controlled and isolated.
- **Monitoring tools**, `screen` command used to log activity uniformly across all three honeypots.
- **Duration**, 12 hours per honeypot.
- **Interaction**, passive monitoring only.
- **Point of entry**, SSH (port 22).

### "Honey"

The various accounts themselves serve as the honey. We seed easy-to-crack usernames and passwords as bait. If a honeypot is not secured carefully, a sophisticated attacker may notice and pivot, so containment is part of the design.

### Vulnerability Mechanics

Attackers access the honeypot via SSH. The intentional vulnerability is **weak passwords on each account**. For the high-privilege admin account, this is especially enticing because rapid access to a high-privilege account would be catastrophic in a real environment.

### Lifecycle

The honeypot lifecycle is:

1. Account is deployed
2. Account is compromised
3. Attacker spends time on the account
4. Allotted time elapses; honeypot is disabled

The **compromised phase is 12 hours**, sufficient to cover the typical crack time for an 8-character password and allow the attacker time to explore. Logging begins as soon as the auth log shows access. The `screen -dmS` command enables session-duration tracking.

### Data Collection

We collect and analyze commands executed in the honeypot via live export of session logs (`copy_auth.sh`). Information extracted includes timestamps of command execution, count of executions, time difference between first and last command, and the specific commands run, to find correlations between account type and observed activity.

---

## Conclusion

This study investigates the relationship between privilege level and the time an intruder spends on a vulnerable system. Three account types, admin, user, and jail, represent decreasing levels of privilege. The hypothesis: higher privilege correlates with longer time-on-system. If supported, this would suggest that requiring elevated privileges may deter attackers and inform server-hardening decisions.

---

## References

- Gubbels, K. (2002). *Hands in the Honeypot.*
- Kelly, G., & Gan, D. (2014). *Analysis of attacks using a honeypot.* https://personal.cis.strath.ac.uk/george.weir/cyfor14/papers/7_kelly_gan.pdf
- Lutkevich, B., Clark, C., & Cobb, M. (2021). *What is a honeypot?* TechTarget. https://www.techtarget.com/searchsecurity/definition/honey-pot
- Mahmoud, R. *Deploying a university honeypot: A case study.* CEUR-WS.
- Prince, M. B., Holloway, L., Langheinrich, E., & Keller, A. M. (2005). *Understanding how spammers steal your e-mail address.* Stanford InfoLab.
- Sobesto, B. (2015). *Empirical Studies Based on Honeypots for Characterizing Attackers Behavior.* https://doi.org/10.13016/M28K7N
