# BayProto

Precision engineering-grade 3D-printed hardware and open-source sizing tools from Castro Valley, CA — 1U/2U rack mounts, conference room iPad PoE glass-mullion enclosures, and rapid custom jigs, fixtures, and replacement parts for engineers, IT/MSP teams, AV integrators, and hardware startups.

- **Website:** [bayproto.com](https://bayproto.com)
- **Ready-to-Ship Hardware Kits:** [bayproto.com/products](https://bayproto.com/products)
- **Custom Tracks:** [Startup Jigs](https://bayproto.com/startup-jigs) · [Rack Mounts](https://bayproto.com/rack-mounts) · [5S & ESD Trays](https://bayproto.com/5s-trays) · [Installer Mounts](https://bayproto.com/installer-mounts) · [Part Rescue](https://bayproto.com/part-rescue)
- **Contact:** [hello@bayproto.com](mailto:hello@bayproto.com)

---

## Open-Source Engineering Tools (Apache-2.0)

Every interactive tool we host runs 100% client-side in your browser — no account, no server-side upload of your sizing specs — and ships with full Apache-2.0 source code here on GitHub:

| Tool | Live Hosted App | Open-Source Repository | What It Checks |
| --- | --- | --- | --- |
| **EIA-310 Rack Fit Calculator (19" & 10")** | [bayproto.com/tools/rack-fit-calculator](https://bayproto.com/tools/rack-fit-calculator) | [BayProto/rack-fit-calculator](https://github.com/BayProto/rack-fit-calculator) | 19" (`444.5 mm`) & 10" (`220.0 mm` max / `210.0 mm` safe) rail openings, `0.5U–4U`, DeskPi RackMate `200/260 mm` depths, vertical `90°` & `2×` stacking, native rack ears, multi-U stacks (`4U–18U`), Power/BTU/UPS estimator, `.svg`/`.json` exports, and zero-dep Node CLI across **45 verified devices** + **16 presets** (Mac mini M4/M1/M2/Studio, NVIDIA DGX Spark / GB10, Minisforum MS-01/MS-A1, OptiPlex Micro, ThinkCentre Tiny, UniFi, MikroTik, FortiGate, Netgate, Pi 5, JetKVM/PiKVM & Sonos Amp) |
| **iPad PoE+ Power & Glass-Mullion Planner** | [bayproto.com/tools/ipad-poe-planner](https://bayproto.com/tools/ipad-poe-planner) | [BayProto/ipad-poe-planner](https://github.com/BayProto/ipad-poe-planner) | IEEE `802.3af` vs. `802.3at` PoE+ delivered wattage, USB-C splitter efficiency, `20%` switch PSU headroom (`1–50` drops), and sunlit glass UV-ASA thermal warnings across **7 Apple iPad generations** |

Pull requests adding new datasheet-verified commercial devices, PoE splitters, or edge-case tests are welcome.

### Open Hardware Datasets (CC-BY-4.0)

| Dataset | License | Repository | Contents |
| --- | --- | --- | --- |
| **EIA-310 Compact Device Dimensions Dataset** | `CC-BY-4.0` | [BayProto/eia-310-rack-dimensions](https://github.com/BayProto/eia-310-rack-dimensions) | **45 datasheet-verified devices** and **16 rack presets** in JSON, CSV, and JSON Schema with `CITATION.cff` (`W × D × H` mm/in, PSU flags, idle/max wattage, `1U`/`2U` and `10"` fit flags), powering [bayproto.com/tools/rack-fit-calculator](https://bayproto.com/tools/rack-fit-calculator) |

---

## Materials, Tolerances & Boundaries

- **Polymers:** PETG-CF (~80 °C HDT matte black), PA6-CF carbon nylon, UV-stable ASA (~95 °C HDT), static-dissipative ESD-PETG (10⁶–10⁹ Ω·cm), and TPU 95A
- **Joinery & QA:** M2–M6 heat-set brass inserts, stainless SHCS fasteners, ±0.15 mm (or ±0.3%) caliper-checked critical dimensions
- **Scope:** Non-safety-critical hardware, prototypes, fixtures, mounts, and external replacement parts only (not certified for food-contact, medical-implant, overhead-lifting, or flight-critical use)
- **Confidentiality:** Mutual NDA available on request; uploaded CAD files stay private and are never used for AI training
