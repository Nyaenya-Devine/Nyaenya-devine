# Devine Nyaenya

Security researcher in Nairobi working authorized bug bounty and coordinated-disclosure programs, alongside application-security and access-control engineering.

I work in systems I own or that a program's scope explicitly authorizes. My projects combine attack simulation with remediation: map the trust boundary, test the control, preserve the evidence, fix the weakness and rerun the test. Findings from third-party programs stay confidential unless the vendor discloses them; my public bug bounty record is on **[YesWeHack as SnakeBOT](https://yeswehack.com/hunters/SnakeBOT)**, and the defensive work below is what I can show in full.

## Selected work

### [Chokepoint](https://github.com/Nyaenya-Devine/chokepoint)
A least-privilege control plane for sensitive human and agent operations. It enforces distinct-requester approval, context-bound mandates and a verifiable audit chain. The test suite covers authorization, cryptography, ledger integrity and anomaly handling.

[Live demonstration](https://chokepoint-demo.vercel.app)

### [Android Reset Lab](https://github.com/Nyaenya-Devine/android-reset-lab)
A simulation for testing abuse paths around irreversible device operations. Eighty-three tests cover authorization, negative paths, detection, workflow safety and sanitization decisions. Attack scenarios include brute force, replay, privilege escalation, unknown devices and unapproved execution.

[Live simulation](https://android-reset-lab.vercel.app)

### [Android Device Management Tool](https://github.com/Nyaenya-Devine/android-device-management-tool)
An experimental Android Enterprise console with explainable fleet posture, policy management and a simulator for high-impact commands. The live Google API path is implemented but remains clearly separated from the public simulation.

[Live demonstration](https://android-device-management-tool.vercel.app)

### [OrbitDesk](https://github.com/Nyaenya-Devine/orbitdesk)
A local-first Modern Workplace operations lab used to practise identity, Conditional Access, endpoint-compliance and audit-driven troubleshooting. It does not connect to a production tenant.

[Open the lab](https://orbitdesk-gamma.vercel.app) · [Product recording](https://orbitdesk-gamma.vercel.app/demo)

### [EndoPima Kenya](https://github.com/Nyaenya-Devine/endopima-kenya)
A bilingual, mobile-first health-awareness and care-navigation prototype. It is not a diagnostic tool and keeps entered information on the device.

[Open the prototype](https://nyaenya-devine.github.io/endopima-kenya/)

### [ncompress — upstream TOCTOU hardening](https://github.com/Nyaenya-Devine/ncompress)
A security patch to the classic Unix `compress` utility, closing a time-of-check-to-time-of-use race in the compression path. It adds `O_NOFOLLOW` so a symlink substituted after the initial `lstat()` is not followed, `O_NONBLOCK` so a path raced to a FIFO cannot hang the process, and an `fstat` check confirming the opened descriptor is still the same regular file that was inspected moments earlier. The upstream test suite passes and the build introduces no new compiler warnings.

[Read the commit](https://github.com/Nyaenya-Devine/ncompress/commit/dd45ae4)

## Current direction

I am pursuing junior penetration-testing, application-security, security-engineering and detection roles, and actively testing authorized bug bounty and coordinated-disclosure programs. Current lab work covers web application testing, Linux and network reconnaissance, access-control abuse, attack simulation and clear remediation reporting.

[Vulnerability research](https://devine-nyaenya-portfolio.vercel.app/vulnerability-research) · [Portfolio](https://devine-nyaenya-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/devine-n-b16776173) · [Email](mailto:devinenyaenya@gmail.com)
