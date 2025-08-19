# Cool Blue Training Plan

Approach to train base competence into a team of relatively new, but willing, staff

## Drivers

- Competition team
- Too much to learn 
- Busy doing other things
- Individuals want to become more competent
- Build a *team* that is competent
- More fighting the attackers, less fighting ourselves (ie making mistakes we have to recover from)

## The “Specialist” Approach

### Strongly Specialise

Severely limit amount of stuff to learn by breaking down topics into a matrix of ‘platforms’ x ‘task’, with supplementary specialist skills for eg, particular tools or tasks.

Platforms: 

- Windows – Active Directory etc
- Linux – users, processors, etc.
- Networking & Routers/firewalls (While there is lots of crossover between windows & networks, and especially linux and networks, there is a convenient separation in skillsets between understanding how networks behave and how to manage routes, and understanding how to explore, harden and manage a particular linux box.)
- Relevant clouds: Google, Azure, AWS, Sharepoint, etc

Phase (NIST CSF variation):

- **Explore**: Discover what is there, where is it, how is it connected
- **Harden**: Lockdown & updates (closing security holes)
- **Patrol**: Continuous looking around the system for key signs of attack
- **Monitor**: Self pen test, centralising (somewhat) logging, automatic alerts.
- **Respond/React**: Quick Reaction Team etc
- **Deceive/Distract**: put in systems that slow attackers

| **Platform/Phase**                                  | **Explore** | **Harden** | **Patrol** | **Monitor** | **React** | **Deceive** |
| --------------------------------------------------- | ----------- | ---------- | ---------- | ----------- | --------- | ----------- |
| Windows & Active Directory                          |             |            |            |             |           |             |
| Networking & Firewalls & Proxies                    |             |            |            |             |           |             |
| Linux Apps: ELK, logging filters, monitoring  tools |             |            |            |             |           |             |

Each cell then describes a very limited specific set of skills that are nevertheless learnable and useful. Assigning people to cells, with suitable overlaps, should provide the mechanism to sufficiently scope individual learning while maintaing full team competence.

### Specialist Roles

That supplement/support the above

| Specialist Role              | Typical Tasks  |
| --------------------------------- | ------------------------------------------------------------ |
| **Firewall  Sentry**              | log onto firewalls, check if rules have changed, check logs  |
| **Forensic  Miner** **(Windows)** | Searching for hidden things in Windows |
| **Forensic Miner (Linux)**   | Searching for hidden things in Linux |
| **Traffic Monitor**               | how to use snort/wireshark filtering, creating alerts        |
| **Log Lumberjack**                | set up feeds of log outputs to central logging (eg ELK)      |
| **Log Monitor**                   | watching ELK displays and creating alerts                    |
| **Blue Pen Patroller**            | wander around network self-pen testing, eg nmap to check  ports |
| **Windows Watchdog**              | check user access, check desktops not logged in, check  policies |
| **Winnie the Pooh**               | set up and monitor deception tools                           |

### Specialist Tools

A range of specific tools and roles, eg packet sniffers, system monitors, self pen-testing, etc:

- "Web Servers" [prob Apache/Tomcat]
- Traffic Monitoring [Wireshark, SNORT]
- System logging & Alerts [configuring rsyslog, ELK]
- Forensics [Autopsy]
- Self-Harm [Kali, Cobolt Blue]

### Externalise Knowledge

Reminder booklets [The Blue Panic Book of Calm] that contain quick-reference instructions for how to carry out tasks when under pressure.

### Bring Known Tools

Bring a USB stick of tools [The Cool Blue Fighting Stick] that we have already trained with and so know how to use.

## Training Outline

**Reading and viewing Materials**: online ‘how to’ guides for specific tasks using specific tools eg namp and WMIC.

**Initial confirm**: Mentoring “Tell me about” / Quizes

**Demonstrations:** Walk throughs/talk throughs

**Practical Static Exercises**: eg vulnhubs or ARES for slowly working through the steps in the task

**Practical Slow-time open attacks:** friendly sysadmins run an attack on a team-defended system, taking the team through each step and what they could/should see

**Practical Competitions:** online competitions vs other people

## Training Sources

*To develop for open source ... sources*

Immersive Labs

Vulnhubs

