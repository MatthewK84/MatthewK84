# Matthew Kolakowski

**[Public index](https://matthewk84.grok.me)**

![System plate: flight, sensing, assurance, and quantitative intervals.](./assets/systems-plate.jpg)

[Work](#01--work) · [Practice](#02--practice) · [Record](#03--record) · [Contact](#04--contact)

**Lead robotics engineer.**

Booz Allen Hamilton · Charlotte, North Carolina

I build the software around small unmanned aircraft: flight dynamics, mission feasibility, runtime assurance, and the instruments that characterize an intercept. If a number cannot be checked, it does not ship.

[matthewk84.grok.me](https://matthewk84.grok.me) · [LinkedIn](https://www.linkedin.com/in/datascientistmk84) · [X](https://x.com/MatthewKolakow9) · matthew.kolakowski@yahoo.com

| Year | Degree | School |
| --- | --- | --- |
| 2025 | MEng, Computer and Electrical Engineering | Dartmouth College |
| 2022 | MS, Analytics | Duke University |
| 2017 | PhD, Business Administration | Oklahoma State University |

Personal public index. Not a Booz Allen Hamilton publication, and not a description of customer systems.

---

## 01 — Work

An index, not a highlight reel. Original public repositories only. Forks of other people's projects stay off this page. Counts are from the public record in November 2026.

### Selected

<details open>
<summary><b>01 · ICS</b> — Sensing · C++ — Truth-grade intercept, kill, and debris data for hit-to-kill counter-sUAS.</summary>

The Interceptor Characterization System is a code infrastructure for characterizing a non-explosive intercept. It adapts stereo-optical tracking and fuses it with position-location information from the interceptor and the target. Stations time-stamp packets, feeds, high-speed frames, and mount angles in UTC nanoseconds from PTP and GPS PPS. A cue brings each mount on target; a closed-loop tracker on the narrow field holds it. Algorithms are modelled in Python first, and the C++ ports are held to golden vectors so a result can be walked back to the raw record.

- Nanosecond UTC time base from PTP and GPS PPS
- Closed-loop optical track plus PLI fusion
- Python reference models, C++ held to golden vectors
- Designed so a measurement stays traceable

Status: active prototype. [MatthewK84/ICS](https://github.com/MatthewK84/ICS)

</details>

<details>
<summary><b>02 · MJKPhysics</b> — Flight · Rust — A six-degree-of-freedom flight dynamics engine for small unmanned aircraft.</summary>

Written in Rust and rendered in the browser with WebGPU. The point of the engine is that an aerospace engineer can audit it: public aircraft data, a pinned toolchain, CI that enforces the engineering standard, and an engineering book beside the code. It targets quadrotors and fixed-wing small UAS. The repository is explicit that this is pre-alpha — the foundation, layering, and error model are what is actually done.

- Six-degree-of-freedom dynamics in Rust
- WebGPU rendering in the browser
- Public, documented aircraft data, not invented tables
- CI and an engineering book, not a demo script

Status: pre-alpha, foundation in. [Repository](https://github.com/MatthewK84/MJKPhysics) · [Engineering book](https://matthewk84.github.io/MJKPhysics/)

</details>

<details>
<summary><b>03 · LangGraph UAS</b> — Flight · Python — The model writes the brief. A calculator writes every number.</summary>

An async graph coordinates validation, live weather, deterministic safety math, and a language-model safety brief, with a Next.js dashboard in front. Reference aircraft are drawn from DIU/DCMA Blue UAS platforms. This is an energy and performance feasibility calculator. It is advisory. It is not a clearance, and the language model is not allowed to invent the numbers.

- Deterministic energy and performance math
- Blue UAS reference set
- Language model confined to the prose brief
- Local demo path that does not need keys

Status: advisory calculator. [MatthewK84/LangGraphUAS](https://github.com/MatthewK84/LangGraphUAS)

</details>

<details>
<summary><b>04 · AuToBoTs</b> — Assurance · Rust — Runtime assurance for UAS controls.</summary>

A Rust runtime concerned with whether autonomous control stays inside claims that can actually be defended. It is not a chatbot attached to a vehicle and not a mission-planning UI. The public scope is narrow on purpose: runtime assurance for unmanned-aircraft controls.

- Rust, aimed at the control runtime
- Assurance of behavior, not generation of plans
- Autonomy work kept separate from the language-model planner

Status: in progress. [MatthewK84/AuToBoTs](https://github.com/MatthewK84/AuToBoTs)

</details>

<details>
<summary><b>05 · Companion Compute</b> — Sensing · Python — Fleet telemetry for the computers that sit beside the aircraft.</summary>

A React console and a per-device agent for Raspberry Pi 5, NVIDIA Jetson Orin Nano, and Pi Zero 2 W. The agent is Python standard library only — no pip on the node. The console polls each device for power, temperature, memory, clocks, fan, and throttle where the board exposes them. The release path fails if the built bundle reaches for anything off the local network.

- Stdlib agent on port 8090, no pip
- Pi 5, Orin Nano, and Pi Zero 2 W
- Simulated and live console modes
- CI gate that rejects external origins

Status: air-gap ready. [MatthewK84/CompanionComputeMonitor](https://github.com/MatthewK84/CompanionComputeMonitor)

</details>

<details>
<summary><b>06 · Time-Series Textbooks</b> — Quantitative · Python — A public shelf of time-series method. 254 stars, 53 forks.</summary>

The most-read repository on the account. It collects resources across the range of time-series analysis rather than shipping one model as a product. It is the open half of a longer quantitative practice: forecasting, conformal intervals, and the habit of checking a model against a record.

- Forecasting and classical time-series method
- A library, not a single notebook with a plot

Status: public reference. [MatthewK84/Time-Series-Textbooks](https://github.com/MatthewK84/Time-Series-Textbooks)

</details>

### Further public work

| | Repository | Domain | What it is |
| --- | --- | --- | --- |
| 07 | [CapeDar](https://github.com/MatthewK84/CapeDar) | Sensing · Python | Headless monitor for TI AWR6843AOP millimeter-wave object detection. |
| 08 | [verdict](https://github.com/MatthewK84/verdict) | Assurance · Go | Deterministic checks for AI, LLM, and ML behavior. |
| 09 | [Conformal Prediction](https://github.com/MatthewK84/MattConformalPrediction) | Quantitative | Early conformal intervals, including how an executive should read one. Upstream tutorial credited in the repo. |
| 10 | [Learning Journey](https://github.com/MatthewK84/LinkedIn-Learning-Journey) | Quantitative | Notes on forecasting, machine learning, Python, and systems engineering. 31 stars. |
| 11 | [Blue UAS Starter](https://github.com/MatthewK84/blue_uas_starter) | Flight · TypeScript | A starter for applications under Blue UAS constraints. Not a platform claim. |
| 12 | [SkyShield ME](https://github.com/MatthewK84/skyshield-me) | Sensing · Python | A regional detection picture: ADS-B fused with social reporting. Not an effector. |
| 13 | [Top 150 Articles](https://github.com/MatthewK84/Top-150-Academic-Articles) | Quantitative | One hundred fifty papers for management and information-systems scholars. |
| 14 | [MBA 8660 Tools](https://github.com/MatthewK84/MBA8660-Decision-Tools) | Quantitative · JavaScript | Decision-tool support for Clemson MBA 8660, Fall 2026. |

---

## 02 — Practice

Three kinds of problem. The same standard on each.

**Flight.** Dynamics and feasibility for small unmanned aircraft. The model may write the brief. It does not write the energy number, the aero table, or the clearance.

**Sensing.** Optical characterization of an intercept, millimeter-wave detection, and telemetry from the computers that fly or sit beside the aircraft. Time bases included.

**Assurance.** Runtime monitors, deterministic checks on model output, and the forecasting record those checks still have to answer to. A plot is not a verification.

**Languages on the record.** Python, Rust, C++, Go, C, R, SQL, SAS.

**Systems on the record.** AWS GovCloud, Azure, Google Cloud, Databricks, Apache Spark, GitHub CI.

---

## 03 — Record

| | | |
| --- | --- | --- |
| Now | **Booz Allen Hamilton** — Lead Robotics Engineer | Operational unmanned systems and robotic implementations. Charlotte. |
| Earlier | **Wells Fargo** — Risk modeling and quantitative forecasting | Models that had to survive a risk committee, not a notebook. |
| Earlier | **Defense Health Agency** — COVID-19 modeling and enterprise data | Enterprise data and epidemic modeling under operational time pressure. |
| Earlier | **Valdosta State University** — Management and quantitative methods | Research and teaching in quantitative methods. |

---

## 04 — Contact

A specific problem is the useful note. Vehicles, models, and measurements that have to hold up outside a notebook.

[matthewk84.grok.me](https://matthewk84.grok.me) · matthew.kolakowski@yahoo.com · [LinkedIn](https://www.linkedin.com/in/datascientistmk84) · [X](https://x.com/MatthewKolakow9)

Rev 2026.11
