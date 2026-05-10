# Analyzing Attackers' Command Behavior in Honeypots Based on Privilege Levels

**University of Maryland, HACS202**
**Authors:** W.C., N.C., H.N., E.G.
**Course Instructor:** [Professor]
**Date:** December 9, 2024

---

## Executive Summary

This research project addressed honeypot configurations and attacker behavior under different privilege conditions, with the goal of better understanding how attacks progress on systems with varying access levels. Existing literature lacked research on honeypots configured with multiple privilege tiers. Our team initially set out to analyze whether the privilege level an attacker has (guest, user, admin) impacts the amount of time they spend on the system.

After conducting research and generating data, we concluded that we could not support or refute the original hypothesis because the data was inconclusive. We pivoted the research question to focus instead on the **type of commands** an attacker executes given the same privilege tiers (admin, user, guest). Our revised question became: *does the privilege level an attacker has impact the quantity of privilege escalation commands attempted and executed?*

Throughout the experiment we collected data on geographic origin of successful logins (via IP addresses) and the commands executed once an attacker gained access. Data was collected from **November 20–30, 2024**. Most successful-login IP addresses originated from **Russia**, followed by **Germany** and the **United States**. The most-executed commands included `apt`, `cd ~; chattr -ia .ssh; lockr -ia .ssh`, `uname -a`, and `uname -s -v -n -r -m`.

---

## Background Research

### Literature Review

A honeypot represents itself on the internet as a potential target, typically a server or other high-value asset, to gather information and notify defenders of any unauthorized access attempts (Lutkevich, 2021). Honeypots aim to trap attackers and let defenders observe their tactics. The goal of this literature review was to form an in-depth understanding of honeypot configuration options and how to draw in attackers in ways that encourage the desired behaviors.

- **Kelly & Gan (2014)**, *Analysis of Attacks Using a Honeypot.* Describes the differences between low- and high-interaction honeypots and how the authors deployed Dionaea. Their finding that most attacks targeted Port 22 informed our SSH-focused approach.

- **Prince et al. (2005)**, *Understanding How Spammers Steal Your E-Mail Address.* Examines email-harvesting through Project Honey Pot, classifying spammers as Hucksters or Fraudsters. Their use of MaxMind GeoIP for geographic analysis directly inspired our IP-geolocation approach.

- **Mahmoud & Pederson**, *Deploying a University Honeypot: A case study.* Explores low-, medium-, and high-interaction honeypots (Cowrie, Dionaea, Heralding, Rdpy, Mailoney). Helped us select the appropriate interaction level for our research question.

- **Djap et al.**, *XB-Pot: Revealing Honeypot-based Attackers' Behaviors.* Discusses port scanning and brute force as common attack patterns, helping us anticipate attacker entry methods.

- **Sobesto (2015)**, *Empirical Studies Based on Honeypots for Characterizing Attackers Behavior.* Examined the impact of warning banners and other controlled variables. Showed us a structured approach to varying experimental parameters.

- **Ramsbrock et al.**, *Profiling Attacker Behavior Following SSH Compromise.* Tracked attacker behavior on a Linux honeypot, including login patterns, configuration changes, and password modifications.

### Limits of Prior Research

Prior research formed a foundation on attacker login behavior and honeypot configuration, but did not establish a clear connection between **privilege level** allowed in a honeypot and attacker behavior. Many reports described what a honeypot is and how to deploy one, but few examined which factors contribute to a successful deployment. This gap is the focus of our project.

---

## Research Modifications

During the compromise phase, we made multiple alterations to honeypot configuration and embedded user accounts to increase functionality and successful logins on each privilege level:

- **Password change.** Passwords on each container were changed from `pass0000` to `1234`, which was one of the most common password attempts in our logs at that point.
- **Username change.** The guest container's username was changed to `guestftp`, which was the third most-attempted username, increasing successful logins.
- **Permission tuning.** We restricted the guest container's user account to read-only access on the `/Users` file to prevent unintended privilege expansion via configuration files.

We also pivoted the research question. The new hypothesis: *based on the permissions established in our containers (admin, user, guest), attackers will attempt privilege escalation commands, such as installing packages, `chmod`, and `sudo -l`, most in the guest container, then the user, then the admin.*

We then collected IP addresses and commands from MITM session logs (Nov 20–30), converted IPs to geographic locations using GeoIP lookup, and used `uniq -c` to count IP origin frequencies. Commands were concatenated alongside their IPs to analyze attack techniques and identify privilege-escalation attempts per container.

---

## Data Collection

We collected IP addresses (with geolocation) and commands executed after successful login to one of our containers. Data came from successful-login records and MITM session logs, parsed from November 20 to November 30 using `grep` and `cut`. After filtering data points without commands and without valid IP addresses, **1,017 data points** were retained for analysis.

---

## Data Analysis

We used `grep` and `awk` to extract per-container records. Example command used to extract user-container activity:

```bash
cat geoip_analysis.txt | awk '/Container ID: user/{print; in_user=1} /--/{if(in_user)print; in_user=0} in_user && !/Container ID: user/ && !/--/'
```

### Findings

- The `/ip cloud print` command was the most commonly used overall, **37 times in admin**, **34 times in user**, and **0 times in guest** (Graphs 1–4, Appendix B).
- A **chi-square test** on command distribution across containers returned **p = 0.0188**, indicating that command-usage distributions were not the same across the three containers (Figure 2).
- IP addresses originated overwhelmingly from **Russia**, followed by **Germany** and **Korea**, in admin and user containers. The guest container showed Russia as the top origin, with Bulgaria, Germany, Korea, and the U.S. tied for second (likely an artifact of low data volume).
- We observed **no successful privilege-escalation attempts** in any container.

![Geographic distribution of successful-login IPs](../images/figure1_geographic_map.png)

![Chi-square observed/expected/p-value table](../images/figure2_chisquare_table.png)

The hypothesis (that attackers would attempt the most privilege-escalation commands in the guest container) was **rejected**.

---

## Conclusion

The hypothesis was rejected. We believe that because **bots were the sole activity** on our server, their uniform interactions produced similar results across all three containers. Within admin and user containers we observed attempts to print device cloud configurations and system information, but the guest container did not replicate these findings. We could not conclude that increased privilege impacted bot interactions, bots likely run a fixed set of commands to test for vulnerabilities regardless of permissions.

### Limitations

- All observed attacks were bot-driven, so we could not study **human** attacker behavior.
- The guest container collected insufficient data to support meaningful comparisons.

### Future Research

- Run honeypots over a longer period to attract more human-driven activity.
- Analyze trends in IP-address geolocation for cybersecurity and fraud detection applications.
- Study long-term engagement (persistence and time-spent) over multi-month windows.

---

## References

- Kelly, G., & Gan, D. (2014). *Analysis of attacks using a honeypot.* https://personal.cis.strath.ac.uk/george.weir/cyfor14/papers/7_kelly_gan.pdf
- Lutkevich, B., Clark, C., & Cobb, M. (2021). *What is a honeypot? How it protects against cyberattacks.* TechTarget. https://www.techtarget.com/searchsecurity/definition/honey-pot
- Mahmoud, R. *Deploying a university honeypot: A case study.* CEUR-WS. https://ceur-ws.org/Vol-2443/paper03.pdf
- Prince, M. B., Holloway, L., Langheinrich, E., & Keller, A. M. (2005). *Understanding how spammers steal your e-mail address.* Stanford InfoLab. http://infolab.stanford.edu/pub/keller/2005/CEAS2005.pdf
- Ramsbrock, D., et al. *Profiling Attacker Behavior Following SSH Compromises.* IEEE. https://ieeexplore.ieee.org/abstract/document/4272962
- Sobesto, B. (2015). *Empirical Studies Based on Honeypots for Characterizing Attackers Behavior.* https://doi.org/10.13016/M28K7N
- Djap, et al. *XB-Pot: Revealing Honeypot-based Attacker's Behaviors.* IEEE. https://ieeexplore.ieee.org/abstract/document/9527422

---

## Appendix A, Lessons Learned

### What we learned

In our deployment, **bots were the sole attackers**. This required multiple modifications to gather data that supported any conclusions. Future work should anticipate bot-dominated traffic and design hypotheses that account for it.

### Feedback on the project

Not all containers and scripts functioned as intended throughout the experiment, leaving gaps in the original data. Future iterations should harden the data-collection pipeline before opening the honeypot to traffic. Constructing a more bot-aware hypothesis up front would also improve outcomes.

### Surprises in attacker behavior

We expected higher container privilege to prompt attempts at escalation, but the captured commands (`apt`, `uname -a`, etc.) showed no such pattern. Commands were largely consistent across all three containers, strong evidence that we were observing scripted bot scans, not human reconnaissance.

### Pitfalls and failures

- Zero successful logins on the user container.
- Minimal interaction (>1 second) on admin and guest containers.
- All logged interactions originated from bots, forcing the research-question pivot.

---

## Appendix B, Figures

### Commands

**Graph 1, Total commands across all containers.** `/ip cloud print` was the most-used, followed by `uname -s -v -n -r -m`. `cd ~; chattr -ia .ssh; lockr -ia .ssh` was the least.

![Graph 1](../images/graph1_commands_all_containers.png)

**Graph 2, Admin container commands.** Same ranking as overall.

![Graph 2](../images/graph2_commands_admin.png)

**Graph 3, User container commands.** Same ranking as overall.

![Graph 3](../images/graph3_commands_user.png)

**Graph 4, Guest container commands.** `uname -s -v -n -r -m` was most-used, followed by `cd ~; chattr -ia .ssh; lockr -ia .ssh`. `/ip cloud print` was not observed.

![Graph 4](../images/graph4_commands_guest.png)

### IP Origins

**Graph 5, Total IP-origin distribution across all containers.** Russia dominant.

![Graph 5](../images/graph5_ip_origins_all.png)

**Graph 6, Admin container IP origins.**

![Graph 6](../images/graph6_ip_origins_admin.png)

**Graph 7, User container IP origins.**

![Graph 7](../images/graph7_ip_origins_user.png)

**Graph 8, Guest container IP origins.** Tied second-place countries reflect low data volume in the guest container.

![Graph 8](../images/graph8_ip_origins_guest.png)

### Reference figures

**Figure 1, Geographic map of successful-login IP origins.**

![Figure 1](../images/figure1_geographic_map.png)

**Figure 2, Chi-square test:** observed, expected, and p-values per container. Expected = (Row Total × Column Total) / Grand Total. **p = 0.0188.**

![Figure 2](../images/figure2_chisquare_table.png)
