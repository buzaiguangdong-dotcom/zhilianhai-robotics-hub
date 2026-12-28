# Zhilianhai Open Robotics Hardware, SDK & 2026 Pricing Dataset

[![Data License: CC BY 4.0](https://img.shields.io/badge/Data%20License-CC%20BY%204.0-blue.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Updated](https://img.shields.io/badge/Updated-2026--12--28-brightgreen.svg)]()
[![Catalog](https://img.shields.io/badge/Bilingual%20Pages-248%20Live-orange.svg)](https://roboworldhub.com/models/)

Open, machine-readable **2026 China & Global Robotics Hardware Specifications, Official SDK / URDF Links, Public Reference Pricing, and Specialty Vertical Sourcing Matrix** maintained by **Zhilianhai Robotics Intelligence** ([RoboWorldHub.com](https://roboworldhub.com/models/) · [OverseaRobot.cn](https://oversearobot.cn/models/)).

> **Scope & Honesty Note:** All prices are compiled from public manufacturer announcements, authorized distributor disclosures, and 2026 market benchmarks for **initial technical & procurement screening**—not binding formal quotations. Every entry links back to official manufacturer websites or official GitHub SDK repositories where publicly available.

---

## Quick Downloads (Machine-Readable Datasets)

| Dataset / Guide | Format | Coverage | Live Download |
|---|---|---|---|
| **Full 2026 Robotics Catalog (EN)** | CSV (`111` rows) | 86+ robot models, 12 head-to-head PKs, 12 China specialty verticals, price & RFQ hubs | [`data/china-global-robotics-catalog-2026.csv`](data/china-global-robotics-catalog-2026.csv) · [Live Mirror](https://roboworldhub.com/models/zlh-2026-robotics-catalog.csv) |
| **Structured 2026 Pricing Benchmarks** | JSON | Tiered USD & RMB public price bands across 7 core robotics categories | [`data/2026-robotics-pricing.json`](data/2026-robotics-pricing.json) |
| **Official Manufacturer SDK & URDF Matrix** | Markdown | Official OEM websites, GitHub SDKs, URDF/MJCF/ROS2/Isaac Sim ecosystem links | [`docs/robotics-sdk-urdf-directory.md`](docs/robotics-sdk-urdf-directory.md) |
| **2026 Robotics Pricing & Buying Guide** | Markdown | Full breakdown of Humanoid, Quadruped, Cobot, Industrial 6-Axis, AMR, Cleaning & Rental ROI | [`docs/2026-robotics-pricing-guide.md`](docs/2026-robotics-pricing-guide.md) |

---

## 2026 Public Price Band Overview (7 Core Categories + 12 China Specialty Verticals)

| Category | Representative Platforms | 2026 Public Ref Price (USD) | Key Hidden Cost / Procurement Caveat | Live Interactive Page |
|---|---|---|---|---|
| **Humanoid Robots** | Songyan Bumi, Unitree R1 / G1 / H2, AgiBot X2, EngineAI PM01, UBTECH Walker S3, 1X NEO | $1,400 – $100,000+ | Base vs. EDU low-level SDK doubles price; dexterous hands add $8k–$25k+ | [EN](https://roboworldhub.com/models/price-humanoid.html) · [ZH](https://oversearobot.cn/models/price-humanoid.html) |
| **Quadruped Robot Dogs** | Unitree Go2 / B2 / B2-W, DEEP Robotics Lite3 / X30, Boston Dynamics Spot | $1,300 – $160,000+ | Thermal PTZ, multi-gas array & IP67/Ex certs add 30%–50% to bare unit | [EN](https://roboworldhub.com/models/price-quadruped.html) · [ZH](https://oversearobot.cn/models/price-quadruped.html) |
| **Collaborative Robots (Cobots)** | AUBO i10, DOBOT CR10A, JAKA Zu 12, Elite, UR5e/10e/20, FANUC CRX | $11,500 – $65,000+ | Turnkey cell (gripper + 3D vision + PLC + safety) = 1.5x–2.2x bare arm | [EN](https://roboworldhub.com/models/price-cobot.html) · [ZH](https://oversearobot.cn/models/price-cobot.html) |
| **Industrial 6-Axis & SCARA** | Epson LS6, Estun ER20, EFORT ER20, ABB IRB 1200/6700, FANUC M-20iD, KUKA KR 210 | $9,000 – $77,000+ | Bare arm + controller excludes welding source, positioner & cell guarding | [EN](https://roboworldhub.com/models/price-industrial.html) · [ZH](https://oversearobot.cn/models/price-industrial.html) |
| **Warehouse AMRs & Cold-Chain Forklifts** | HIKROBOT Q3, Geek+ P800, SEER AMB300, VisionNav -25°C Forklift | $9,800 – $68,000 | RCS fleet scheduler, WMS integration & -25°C heated LiDAR/battery kits | [EN](https://roboworldhub.com/models/price-amr-agv.html) · [ZH](https://oversearobot.cn/models/price-amr-agv.html) |
| **Commercial Cleaning Robots** | PUDU CC1, Gaussian Scrubber 50 Pro, ECOVACS DEEBOT PRO | $7,700 – $28,000+ | Elevator relay integration, auto water dock & monthly rental alternatives | [EN](https://roboworldhub.com/models/price-cleaning.html) · [ZH](https://oversearobot.cn/models/price-cleaning.html) |
| **12 China Specialty Verticals** | Solar dry-cleaning, High-rise facade, Underwater ROV, Firefighting/Ex-proof, Substation rail, Commercial wok/coffee, Exoskeletons, Orchard UGV, Construction finishing, Pipe CCTV | $350 – $500,000+ | Export CE / UL / NSF / ATEX / UN38.3 certifications must be verified pre-PO | [See Specialty Index Below](#china-specialty--niche-robot-verticals-12-guides) |

---

## China Specialty & Niche Robot Verticals (12 Guides)

- **Badminton, Table Tennis & Sports Rally Robots**: [EN](https://roboworldhub.com/models/spec-badminton-sports-robot.html) · [ZH](https://oversearobot.cn/models/spec-badminton-sports-robot.html)
- **Waterless Solar Panel Cleaning Robots**: [EN](https://roboworldhub.com/models/spec-solar-panel-cleaning-robot.html) · [ZH](https://oversearobot.cn/models/spec-solar-panel-cleaning-robot.html)
- **High-Rise Facade & Glass Cleaning Robots**: [EN](https://roboworldhub.com/models/spec-facade-glass-cleaning-robot.html) · [ZH](https://oversearobot.cn/models/spec-facade-glass-cleaning-robot.html)
- **Underwater Inspection ROV & Ship Hull Cleaning**: [EN](https://roboworldhub.com/models/spec-underwater-hull-cleaning-rov.html) · [ZH](https://oversearobot.cn/models/spec-underwater-hull-cleaning-rov.html)
- **Firefighting Robots & Explosion-Proof Quadrupeds**: [EN](https://roboworldhub.com/models/spec-firefighting-robot-dog.html) · [ZH](https://oversearobot.cn/models/spec-firefighting-robot-dog.html)
- **Substation Patrol & 10 kV Live-Line Power Robots**: [EN](https://roboworldhub.com/models/spec-live-line-power-robot.html) · [ZH](https://oversearobot.cn/models/spec-live-line-power-robot.html)
- **Commercial Stir-Fry Wok & Unmanned Coffee Kiosks**: [EN](https://roboworldhub.com/models/spec-commercial-cooking-coffee-robot.html) · [ZH](https://oversearobot.cn/models/spec-commercial-cooking-coffee-robot.html)
- **Medical Rehab, Industrial & Hiking Exoskeletons**: [EN](https://roboworldhub.com/models/spec-exoskeleton-rehab-robot.html) · [ZH](https://oversearobot.cn/models/spec-exoskeleton-rehab-robot.html)
- **Orchard Air-Blast Spraying UGVs & Agri Robots**: [EN](https://roboworldhub.com/models/spec-agri-orchard-spraying-robot.html) · [ZH](https://oversearobot.cn/models/spec-agri-orchard-spraying-robot.html)
- **Construction Plastering, Painting & Concrete Robots**: [EN](https://roboworldhub.com/models/spec-construction-finishing-robot.html) · [ZH](https://oversearobot.cn/models/spec-construction-finishing-robot.html)
- **-25°C Cold-Storage Unmanned Forklifts & Heavy AMRs**: [EN](https://roboworldhub.com/models/spec-coldchain-forklift-amr.html) · [ZH](https://oversearobot.cn/models/spec-coldchain-forklift-amr.html)
- **Municipal Pipe CCTV Crawlers & Utility Tunnel Robots**: [EN](https://roboworldhub.com/models/spec-tunnel-pipe-inspection-robot.html) · [ZH](https://oversearobot.cn/models/spec-tunnel-pipe-inspection-robot.html)

---

## Contributing & Corrections

Spot a newer OEM MSRP, official URDF/MJCF repository, or updated SDK release? Open an Issue or Pull Request with a verifiable public manufacturer link.

- **English Interactive Hub & Buy-vs-Rent ROI Calculator**: https://roboworldhub.com/models/
- **Chinese Robotics Portal & 1,854+ China Supplier Directory**: https://oversearobot.cn/models/
- **YouTube Technical Breakdowns**: https://www.youtube.com/@ZhilianhaiTech
- **Contact / OEM Corrections**: `buzaiguangdong@gmail.com`
