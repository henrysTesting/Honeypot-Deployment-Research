# Assignment 1, Research Question and Experiment Design

**University of Maryland, HACS202**
**Authors:** W.C., N.C., H.N., E.G.

> Review of two foundational research papers on honeypot warning banners and surveillance, used to inform our experimental design.

---

## Paper 1, Warning Banner Effects on System Trespassing

### Research Questions

1. Does a warning banner displayed when a system trespasser intrudes for the first time immediately terminate the session?
2. Does the banner reduce the frequency of repeated trespassing on the target computer?
3. Does the banner affect the duration of first and repeated trespassing incidents?
4. Do varying computer configurations condition the banner's effect on duration?

### Hypotheses

1. A warning banner could discourage, encourage, or have no effect on the progress of a first system-trespassing incident.
2. The presence of a sanction threat reduces the frequency of repeated trespassing on the target.
3. A warning banner shortens the duration of both first and repeated incidents.
4. Large RAM and high bandwidth attenuate the banner's effect, the effect will be less pronounced on high-spec computers than on low-spec ones.

### Experimental Design 1

- **80 public IP addresses**, provided by the IT team of a large American university; identical computers deployed.
- **Vulnerability:** trespassers had to break in through frequently scanned, vulnerable entry points using cracking toolkits.
- **The "honey":** access to computers of a large, known American university. Useful to attackers because they could be used remotely as launch points without being tracked.
- **Treatments:** control (no banner) vs experimental (banner shown after trespass).
- **Interaction level:** low.
- **Lifecycle:** 30-day maximum compromise window before block-and-clean.
- **Experiment duration:** 2 months.

### Experimental Design 2

- **300 IPs** on the same university network.
- **Vulnerability:** same, frequently scanned, vulnerable entry points.
- **The "honey":** a genuine network environment that denies login attempts until **150–200** attempts are made; once reached, the attacker is assigned to one of 16 target configurations.
- **Factorial design:** 2 [banner / no-banner] × 2 [low/high RAM] × 2 [low/high bandwidth] × 2 [low/high disk space].
- **Interaction level:** high (between 150 and 200 login attempts).
- **Lifecycle:** 30-day compromise window.
- **Experiment duration:** 6 months.

---

## Paper 2, Surveillance Banner Effects

### Research Questions

1. Does a surveillance banner displayed to system trespassers upon entry influence the seriousness of a trespassing event?
2. Does the surveillance banner reduce the volume and probability of repeated trespassing?
3. Does the banner's effect on engagement decay across subsequent trespassing incidents?

### Hypotheses

1. A surveillance banner reduces the probability of computer commands being entered during a first trespassing incident.
2. A surveillance banner reduces the probability and frequency of repeated trespassing.
3. The banner's effect may decay beyond the first incident on subsequent ones.
4. A surveillance banner reduces command entry on a *second* incident if the intruder did not engage previously.
5. A surveillance banner has a null effect on the second incident if commands were already typed during the first.

### Experimental Design

- **300 public IPs** of a large American university, with experimentally controlled target computers on the university's network.
- **Vulnerability:** honeypots emulated natural systems with vulnerable entry points and Linux operating systems. Trespassers used toolkits to acquire credentials.
- **The "honey":** access to a system where attackers could enter commands to gather intel, manipulate content, or install backdoors.
- **Treatments:**
 - Banner-only: *"This system is under continuous surveillance. All user activity is being monitored and recorded."*
 - Surveillance-software-only: open-source Zabbix + a custom agent named `monitor` that checked system configurations.
 - Banner + surveillance software.
 - Neither (control).
- **Lifecycle:** 30-day compromise window.
- **Experiment duration:** 7 months.
