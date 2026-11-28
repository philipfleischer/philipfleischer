# Philip Elias Fleischer

Master's student in Informatics (Programming and System Architecture) at the University of Oslo. I am building a career in **infrastructure, cloud and security**, and I learn best by building systems and explaining why they are designed the way they are.

I am most interested in how systems are structured and who should have access to what: identity, trust, and the trade-offs between security, performance and reliability, especially across the edge, fog and cloud. I use AI tools to look things up, get feedback on design decisions and review text, but I write the code and configuration myself and I make sure I can explain everything I deliver.

---

## Current focus

- **[hybrid-edge-platform](https://github.com/philipfleischer/hybrid-edge-platform)** (started November 2026)  
  My main project. A hybrid platform with an Azure hub and an edge site, built entirely from code: Terraform and GitHub Actions with OIDC, Entra ID, Key Vault, AKS, WireGuard, K3s, Prometheus and Grafana, Microsoft Sentinel and Azure Policy. It also contains the testbed for my master's thesis. The architecture, technology choices and plan are written down, and the implementation is the next step.

- **Master's thesis: certificate-based service authentication at the edge** ([edge-cert-auth-study](https://github.com/philipfleischer/edge-cert-auth-study))  
  An experimental study of how short-lived certificates and mutual TLS (SPIFFE/SPIRE) behave when the link to the certificate issuer is slow, lossy or cut. It measures availability, exposure after certificate removal and performance, with the aim of giving design guidance for scenarios such as healthcare equipment and remote energy infrastructure.

- **Certifications (planned)**  
  AZ-104 Azure Administrator over the winter, SC-200 Security Operations Analyst in spring 2027, then Terraform Associate, CKA and SC-500 later.

---

## Interests

- Azure, infrastructure as code and automation
- Cloud and infrastructure security: identity and access management, zero trust, detection and incident response
- Cloud, fog and edge computing
- Identity and access management, zero trust
- Cybersecurity in industrial control systems (critical infrastructure, IEC 62443)
- Distributed systems and networking fundamentals
- Practical, responsible use of AI tools in engineering

---

## Courses and security focus

This year I am deliberately building a security profile alongside the cloud work:

- **TEK5520 Cybersecurity in industrial systems** (autumn 2026, completed): a WannaCry analysis and a risk assessment of a floating LNG facility using IEC 62443 zones and conduits.
- **IN4180 Cyber operations** (spring 2027): monitoring, detection and incident response. Paired with SC-200 and the detection rules in hybrid-edge-platform.
- **IN5080 Security and risk management** (spring 2027): threat and risk assessment, which I will apply to the platform.
- **IN5031 Protocols and AI for the future Internet** (spring 2027): network quality of service and degraded links, which supports the thesis experiments.

---

## Projects

- **[Zero-Trust Continuum](https://github.com/philipfleischer/zero-trust-continuum)**  
  A zero trust architecture for edge, fog and cloud with a digital substation as the scenario, based on NIST SP 800-207 and IEC 62443. Most components are written in Go. Architecture and first components are in place; measurements are future work.

- **[GeoScore](https://github.com/philipfleischer/GeoScore)**  
  An Android app in Kotlin that combines data from Frost, NVE and Geonorge into a risk score for floods and landslides. Built in a team of six, where I was the agile scrumban team lead and set up the architecture and system design.

- **[Replicated Bank Account](https://github.com/philipfleischer/IN5020-A2-G1-RBA)**  
  A bank account replicated across several servers using Java RMI and totally ordered broadcast (IN5020 Distributed Systems).

- **[Statistics RMI](https://github.com/philipfleischer/IN5020-A1-G1-RMI)**  
  A statistics server using Java RMI (IN5020 Distributed Systems).

- **[Network Programming](https://github.com/philipfleischer/Network-Programming)**  
  Small Python projects covering TCP/IP sockets, application-layer protocols (HTTP, SMTP, FTP, IMAP), encryption and concurrency.

---

## Links

- **Portfolio:** https://philipfleischer.github.io
