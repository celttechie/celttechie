# Brian Jarrett
**Staff Platform Engineer & Systems SRE | Software Engineering, Virtualization & FedRAMP ATO**

[Portfolio](https://celttechie.github.io/) · [Resume (PDF)](https://celttechie.github.io/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/bjarrett) · [Technical Execution & Learning](https://celttechie.github.io/articles/technical_execution_and_rapid_learning/)

I build software, automation, and virtualization platforms for regulated environments—most recently leading reliability and FedRAMP ATO compliance across **6,000+ nodes at Cisco** and contributing upstream to **CNCF KubeVirt CDI**. Nearly 30 years across hardware diagnostics (USAF AWACS), pre-Sysprep Windows disk cloning (`ImageCast IC3`), commercial PHP/Python software engineering (`Centre/SIS`), distributed storage (`Ceph`), and Linux/cloud-native infrastructure.

### Featured Engineering & Open Source
| Project | Focus | Highlights |
| :--- | :--- | :--- |
| [**airgap-build-factory**](https://github.com/celttechie/airgap-build-factory) | Air-Gap CI/CD / K3s / Kyverno CEL | Two-enclave (`low-side` → `high-side`) CDS build factory with Kyverno v1.20 CEL DISA STIG/Cosign & MITRE SAF NIST 800-53 evidence, Prometheus/Grafana telemetry, and offline local-LLM RCA triage |
| [**uds-vm-operator**](https://github.com/celttechie/uds-vm-operator) & [**KubeVirt CDI #4340**](https://github.com/kubevirt/containerized-data-importer/pull/4340) | Go / KubeVirt / Zarf | Air-gap Kubernetes VM operator & `uds-vmctl` CLI (`v0.6.0-sec`, `Python kopf` → `Go controller-runtime`) with rolling VM pools, Prometheus SLO telemetry, Trivy zero-`HIGH`/`CRITICAL` distroless image, NIST 800-53 Lula OSCAL validation, and upstream CDI upload checksum validation |
| [**enterprise-ha-platform**](https://github.com/celttechie/enterprise-ha-platform) | EKS / GKE / Talos / GitOps | Multi-AZ AWS EKS, GCP GKE & 6-node Talos KVM platform with OpenTofu IaC, Crossplane XRDs, Argo CD `ApplicationSet` + ESO, Gateway API, CloudNative-PG HA PostgreSQL, KEDA (2→25), and verified zero-5xx `k6` chaos drills (`p95=4.24 ms`) |
| [**tactical-edge-gateway**](https://github.com/celttechie/tactical-edge-gateway) & [**tactical-edge-sdn**](https://github.com/celttechie/tactical-edge-sdn) | Edge / DDIL / Netlink | Async Python MAVLink/ROS2 → TAK/CoT gateway & WireGuard/FRRouting/Netlink SD-WAN with Zarf / Kyverno CEL / MITRE SAF / CDS |
| [**openshift-ai-infrastructure**](https://github.com/celttechie/openshift-ai-infrastructure) & [**openshift-sno-lab**](https://github.com/celttechie/openshift-sno-lab) | OpenShift / VFIO / vLLM | OpenTofu SNO (`<10ms` etcd fsync), PCIe VFIO GPU passthrough, NVIDIA CDI & vLLM Day-2 runbooks |
| [**FROGlib**](https://github.com/FROG3160/FROGLib) *(Team 3160)* | Robotics / Python | 10+ years mentoring FIRST Robotics; swerve kinematics, AprilTags vision & CTRE Phoenix 6 motor simulation |

### Background Highlights
* **Cisco Systems (`2016–2026`):** Technical Leader & Senior SRE across **6,000+ FedRAMP Moderate nodes**; directed **Log4j** zero-day response, built a **Flask / Plotly Dash / PostgreSQL / TabPy** SRE Error Budget platform (**~10x** remediation throughput), automated **DISA STIG XCCDF** & **80,000-record ConMon** pipelines, and resolved a **Windows Sysprep `specialize` / `cloudbase-init`** race condition via `SetupComplete.cmd`.
* **ALS (`2014–2016`):** Architected **Ceph RBD** distributed storage for VMware ESXi (validated 2-of-3 node failure tolerance) and **Python/SQLAlchemy** data-integrity migrations.
* **Foundational Software, Infra & QA (`1997–2014`):** 8 years contract Software Engineer for **Glenn Abbey Software** on **Centre/SIS** (PHP `CalcGPA.php`, SQL migrations, Python `APSCN` ETL); **Garfield County SD 16** (Flask/SQLAlchemy AD sync **-97%** tickets, XenServer); **StorageSoft `ImageCast IC3`** (solved duplicate Windows NT **Machine SIDs** in the registry before Microsoft Sysprep existed).
* **U.S. Air Force (`1991–1995`):** E-3 Sentry (AWACS) radar specialist — **Honor Graduate (99% avg)** & **Senior Airman Below-the-Zone**. U.S. Citizen, clearance-eligible.

**Production Core:** Python (Flask, Plotly Dash, Pandas, SQLAlchemy) · PHP · PostgreSQL · Linux (RHEL/Ubuntu) · KVM/Libvirt · VMware ESXi · OpenStack · Ansible · Ceph  
**Active Lab & Open Source:** Go · AWS EKS / K3s / OpenShift · KubeVirt / CDI · OpenTofu · Crossplane · Argo CD · KEDA · Kyverno CEL / MITRE SAF · Zarf / Lula (OSCAL)
