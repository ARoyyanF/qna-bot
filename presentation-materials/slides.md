# VertEYE

**"The 10-second biological gatekeeper for industrial safety."**
Ensuring every worker returns home safely, every single day.

* **SDG 3 HEALTH:** Global scale life-saving technology.
* **SDG 8 HUMANITY:** Protecting workers from operational exploitation.
* **PREVENTIVE POWER:** Stopping fatalities before the engine starts.

---

## The Problem
**Mr. Budi's Story (HSE Manager with 15 years of experience):**
* **03:00 AM Shift:** Pre-start check is filled with no verification.
* **2 hours later:** Incident occurs.

---

## The Solution: Contactless Fatigue Screening
* **Under 10 seconds:** Fit or Flag in just 10 seconds.
* **Biology, not paperwork:** PLR + Saccades + rPPG in one automated kiosk flow.
* **Edge Computing:** Runs locally on-device. No cloud. No lag.

---

## Market Opportunity & ROI

* **TAM ($190 M):** Global Safety Tech.
* **SAM ($29 M):** Indonesia Mining HSE Market.
* **SOM ($2.6 M):** Year 3-4 Target, 150 sites.
* **B2B Initial Focus:** Tier-2 Mining Contractors & Operators in Indonesia (Strategic Targets include DH, geo, PETROSEA).

### ROI Battlefield
| The Cost of Inaction | Metric | VertEYE |
| :--- | :--- | :--- |
| **$5.0M+** (Total Loss) | **Asset Damage** | **SECURE INVESTMENT** (Zero Loss) |
| **14+ Days** (Investigation)| **Downtime** | **100% CONTINUITY** (Auto-Gate) |
| **Critical** (Brand Damage) | **ESG Score** | **ESG LEADERSHIP** (AI-Verified) |

*Note: One fatigue incident costs $5M+. VertEYE costs less than 1% of that per year.*

---

## Go-To-Market Strategy

1.  **Entry Point (Q3-Q4 2026)**
    * **Target:** 10 Kiosks across 2-3 Mining Sites.
    * **Tactics:** Free pilot → Paid subscription. Direct to HSE via ITB alumni network.
2.  **The Base Line (Q1-Q2 2027)**
    * **Target:** 40 Kiosks (Compliance-Ready Status).
    * **Tactics:** The Moat: ISO 45001 certification + API integration into client HRIS.
3.  **Land & Expand (2027 - 2028)**
    * **Target:** Scale to 150 - 750 Kiosks (Market Dominance).
    * **Tactics:** Proven $15K savings data + ESG mandate = intra-company rollout.

---

## Business Model & Unit Economics

### Dual-Engine Revenue Stream
* **Cost:** Device and Installation Cost = $2,555 per Kiosk
* **Gross Margin:** +74%
* **Revenue:** Setup Fee, SaaS License = $5,500 per Kiosk | $3,600 /Year

1.  **Deployment & Integration**
    * One-time setup fee per kiosk unit.
    * Guarantees API synchronization with existing ERP and turnstile systems.
2.  **Biological Subscription**
    * Annual SaaS License: Fixed recurring revenue of $3,600/year per active kiosk.
    * Scalability Logic: "Every life protected is recurring revenue."

### Unit Economics KPI
* **Customer Acquisition Cost (CAC):** $4,380 / unit
* **One Time Deal Revenue:** ~$17k+
* **Ratio:** 3.95 X LTV/CAC

---

## Financial Projection & Break-Even

We plan to reach our **Break-Even Point (BEP) in Year 3** with ~168 kiosks deployed. (BEP: 3.27, Profitability Index: 2.65).

* **Year 1 Revenue:** $91,000
* **Year 2 Revenue:** $314,000
* **Year 3 Revenue:** $1,165,000
* **Year 4 Revenue:** $2,662,500
* **Year 5 Revenue:** $4,950,000

**Key Performance Indicators:**
* **Milestone 1:** 10 Sites, 1,000 workers → Market Validation.
* **Milestone 2:** 10,000+ Active Daily Users → Data Supremacy.
* **Milestone 3:** 100,000 workers daily, High LTV → Profitability at Scale.

---

## The Strategic Landscape: The Superiority Matrix

While competitors react to fatigue *inside the cabin*, VertEYE prevents it *at the gate* through objective biological validation.

* **Objective & Preventive (Leaders):** VertEYE
* **Objective & Individual/Expensive:** Hexagon, Wenco
* **Subjective & Reactive/Administrative:** SAP SuccessFactors, Cority
* **Objective & Reactive - In-Cabin:** DSS CAT

### The Technical Moat
* **PLR Precision:** An algorithm that distinguishes between biological drowsiness and ambient light conditions.
* **Edge Processing:** Analysis is performed locally on the device, guaranteeing speeds of <10 seconds without cloud lag.
* **Mining-Hardened:** Sensors that remain accurate even when exposed to extreme dust and high vibrations.
*(Note: Current limitation is no field deployment yet. Hardware validation planned Q2 2026).*

---

## The Team

*4 disciplines, 1 mission: Physics builds the sensor. Engineering integrates the system. Business scales the revenue. Design ensures adoption.*

* **Poggy Gultom (CEO) - Electrical Engineering, ITB:** Led the team to ensure timely execution and high-quality deliverables.
* **Ahmad Royyan (CTO) - Physics, ITB:** Researched and designed the full 3-signal detection pipeline.
* **Ali Al Kaff (COO) - Entrepreneurship, ITB:** Built the NPV model, sensitivity analysis, and $1M allocation strategy.
* **Izzah Imani (CMO) - Visual Communication Design, ITB:** Created the kiosk UX ensuring <10 second operator flow.

---

## Our Ask: $1M Allocation for Execution

### Phase 1 ($50,000)
* **51% ($25,500):** Hardware Procurement & Edge Computing
* **20% ($10,000):** Algorithm Hardening & Cloud Infrastructure
* **17% ($8,500):** Field Operations & Pilot Deployment
* **12% ($6,000):** Preliminary Compliance & Audits

### Phase 2 ($1,000,000 Total Allocation Frame)
* **45% ($427,500):** Mass Manufacturing & Hardware CAPEX
* **35% ($332,500):** Operational Scaling & Team
* **15% ($142,500):** Compliance & API Enterprise
* **5% ($47,500):** Buffer/Contingency

* **Proven Performance:** < 10s screening in harsh environments & verified safety impact.
* **Market Expansion:** Scale to 150 units for major mines; funding manufacturing & safety standards.

**Contact Us:**
* Email: contact@verteye.pro
* LinkedIn: linkedin.com/in/poggymacello

---
---

# APPENDIX: TECH

### Hardware & Edge Computing Architecture
To prevent frame-dropping and eliminate the need for heavy cloud computing, the system relies on a localized edge architecture.
* **Compute Core:** NVIDIA Jetson Orin NX 16GB (100 TOPS via Ampere GPU).
* **Camera Hardware:** FLIR Blackfly S capturing uncompressed raw frames.
* **Camera Integration:** Spinnaker SDK (FLIR's proprietary SDK) to guarantee zero-latency data transfer.
* **Concurrency:** We make sure to prevent USB bus crowding and Python Global Interpreter Lock (GIL) thrashing, ensuring no dropped frames disrupt the 120 FPS math.
* **C++ Deployment (Future Scale):** More kiosks per Jetson using Zero-Copy memory and custom Gigabit Ethernet (GigE) industrial carrier boards to bypass I/O bottlenecks.

### Clinical Metrics & Hardware Thresholds
Standard 30 FPS webcams are mathematically insufficient for capturing microscopic neurological reflexes. The system architecture is dictated by clinical physiological realities.

| Metric | Physiological Speed | Hardware Requirement |
| :--- | :--- | :--- |
| **Saccadic Vectors** | >240°/sec velocity; 20-100ms duration. | 120 FPS (8.3ms/frame) minimum; 224x224 px eye crop. |
| **PLR (Pupil)** | 180-230ms latency; 5.65 mm/s constriction. | 120 FPS minimum; ~300 px eye bounding box. |
| **PPG (Pulse)** | 0.7-3.0 Hz (42-180 BPM). | 30 FPS (Downsampled from main feed to save compute). |

### 10-Second Execution Pipeline
The entire fatigue detection pipeline operates in under 10 seconds via multithreaded processing:
* **Phase 1:** Target Acquisition (0.0s - 1.0s)
* **Phase 2:** The Flash & Capture (1.0s - 9.0s)
* **Phase 3:** Sensor Fusion & Verdict (9.0s - 10.0s)

### Methodology Breakdown
1.  **Pupillary Light Reflex:** Get stream & bounding box → 200ms flash → Calculate pupil response.
2.  **Saccadic Reflex:** Get stream & bounding box → Rapid random dots to track → Calculate eye traversal speed.
3.  **rPPG (Remote Photoplethysmography):** Get stream & bounding box → 2-3 second stream of ROI → Calculate heartrate.

### Inherent Anti-Spoofing (Liveness Detection)
Because the system measures autonomic physiological responses, it features zero-cost, inherent liveness detection without requiring separate anti-spoofing models.
* **rPPG:** High-resolution photos or video playbacks lack a micro-vascular pulse. An HR reading of 0 or the detection of digital pixel refresh rates instantly flags a spoof.
* **PLR:** A static mask or a pre-recorded video cannot perfectly time a pupil constriction 200ms after the kiosk's randomized white light flash. The system demands a localized, synchronized neurological reaction.

### Our Advantage

| Approach | Limitation | VertEYE Advantage |
| :--- | :--- | :--- |
| **Self-report questionnaire** | Subjective, easy to underreport | Objective physiological measurement |
| **Single-signal eye system** | Fragile under noise or occlusion | Redundant multi-modal sensing |
| **End-to-end black-box model** | Hard to audit and tune on edge | Transparent signal-processing pipeline |

**Why PLR + saccades + rPPG?**
* Fatigue signals appear in eyes and cardiovascular response before self-report is reliable.
* We use pre-trained vision + classical signal processing for speed and auditability. No custom deep model training required for core inference.
* Multi-modal eye metrics have strong fatigue linkage.

---
---

# APPENDIX: FINANCE

### Base Income Statement Highlights (Years 1-5)

| Metric | Year 1 | Year 2 | Year 3 | Year 4 | Year 5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Total Revenues** | $91,000 | $314,000 | $1,165,000 | $2,707,500 | $5,130,000 |
| **Total Variable Costs** | $(9,250) | $(27,750) | $(101,750) | $(208,125) | $(346,875) |
| **Gross Profit** | $81,750 | $286,250 | $1,063,250 | $2,499,375 | $4,783,125 |
| **Total Operating Expenses** | $(276,000) | $(437,225) | $(457,261) | $(693,449) | $(968,138) |
| **EBIT (Operating Income)** | $(194,250) | $(150,975) | $605,989 | $1,805,926 | $3,814,987 |
| **Net Income (After 22% Tax)** | $(194,250) | $(150,975) | $472,672 | $1,408,622 | $2,975,690 |

### Capital Budgeting & Investment Evaluation
* **Discount Rate:** 17.03%
* **Net Present Value (NPV):** $1,461,420
* **Internal Rate of Return (IRR):** 68.8%
* **Payback Period:** 3.08 Years
* **Profitability Index (PI):** 3.38x

### Sensitivity & Scenario Analysis (NPV)
* **Base Case (Target):** $1,461,420 (Probability 60%)
* **Worst Case (Pessimistic):** $273,556 (Probability 20%) - *Commodity downturn cycle & Rupiah depreciation (-30% unit sales).*
* **Best Case (Optimistic):** $1,887,902 (Probability 20%) - *Stricter safety regulations & high commodity prices (+40% unit sales).*
* **Total Expected NPV:** $1,309,144

### Value-Based Pricing Logic
* **Total Mining Business Licenses (IUP):** 5,490
* **Active Small-Medium Mining Companies (Target):** 1,958 companies
* **Loss per Fatal Accident (Old System Proxy):** > $1,000,000 (Based on truck cost + downtime)
* **Expected Incidents per Year:** 29.37 cases (1.5% probability)
* **Expected Minimum Industry Loss:** $29,370,000
* **Expected Annual Loss per Company:** $15,000
* **VertEYE Proposed Price per Company:** $3,200 - $6,500 (Captures 21%-43% of expected loss value)