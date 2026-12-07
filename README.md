# Lab Writeups

Technical writeups from hands-on security lab work — vulnerable-machine exploitation and infrastructure/DFIR deployments. Commands, reasoning, and the actual errors hit along the way are included, not just the final result.

- [Kioptrix Level 1](kioptrix-level-1/) — two independent remote exploitation paths (Apache OpenFuckV2 buffer overflow, Samba trans2open RCE) to root.
- [Kioptrix Level 2](kioptrix-level-2/) — documented SQLi bypass didn't reproduce, pivoted to OS command injection in a network diagnostics tool for a reverse shell. Stopped short of privilege escalation — documented honestly as a partial compromise.
- [Metasploitable2](metasploitable2/) — vsftpd 2.3.4 backdoor exploitation via Metasploit, including the real troubleshooting (typo'd option, missing LHOST, a module safety check that needed to be understood, not just bypassed).
- [GRR Rapid Response deployment](grr-deployment/) — containerized DFIR lab (team project I led), Docker Compose + Fleetspeak, endpoint enrollment, and six completed investigation Flows.

More to come: PortSwigger Web Security Academy labs.
