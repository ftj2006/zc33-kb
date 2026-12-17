---
tags:
  - Engine & Power
  - Drivetrain
  - Ownership
  - Stage 1
  - Stage 2
---

# Tuning (ECU)

!!! abstract "In short"
    - **Stage 1 is the most recommended first mod.** It is a software-only flash that needs no hardware. Owners report roughly **+10–20 kW** and a much stronger mid-range.
    - **Stage 2 needs supporting hardware** (intake, downpipe and intercooler). Peak numbers barely move from Stage 1, but the curve is smoother and holds power longer, especially in heat.
    - **Local tuning is mostly done in Gauteng, Cape Town and Durban.** Rommies Auto Tuning (JHB) is the most-cited name. ATM (Cape Town), AutoPitStop, Celtic Tuning (Meyerton) and a few Durban shops are also used. Automatic gearboxes are still hard to tune.
    - **Piggyback chips are mostly rejected.** Owners say the factory ECU overrides them. A full ECU flash is the community consensus.
    - **Dyno numbers are only comparable on the same dyno.** Treat peak figures from different shops with caution.

## Which stage do you need?

| Your setup | Community view |
|---|---|
| Stock hardware, daily driving | Stage 1 flash is the best value. No hardware is needed, and owners say Suzuki does not check for flashes. |
| Stock + exhaust or intake only | Stage 1 is fine and is the usual next step. Owners note the car can run slightly rich at idle with intake/exhaust mods. |
| Stage 1 + decat downpipe | Tune needed. Several owners report lost low-end torque and rich running without a decat-aware map. Ask for a "stage 1.5" or downpipe-aware map. |
| Stage 2 (intake + downpipe + intercooler) | The target for most owners. Smoother torque, better throttle response and steadier boost in heat. |
| Hybrid turbo | Needs a custom tune. Owners call it "stage 2.5". Some recommend octane booster or ethanol. |
| Stage 3 / big turbo / track | Expect clutch and driveline upgrades. Most owners stop at hybrid-level builds. |

!!! tip "Tune first"
    Owners consistently say a tune gives more per rand than any hardware mod. The usual advice is: tune first, then supporting hardware, then a Stage 2 map once the parts are in.

## Options compared

Prices are as reported by owners, in ZAR, with the year. Maps and prices change often, so confirm before booking.

| Option (provider) | Key specs / claims | Price reported | Community verdict |
|---|---|---|---|
| **Rommies Auto Tuning** (Lonehill/Fourways, JHB), Stage 1 | Peak boost about 1.35–1.4 bar. No hardware needed. | **R5,175 incl VAT** (2026 list; R4,500 ex VAT quoted 2025). R5,500 (2022). | Most-recommended. Owners report few issues and say the tuner will flash back for a claim. |
| Rommies, Stage 2 | Needs intake, downpipe and intercooler | **R6,325 incl VAT** (2026); R6,500 (2022) | Smoother curve and stronger top-end than Stage 1. Owners say this is the sweet spot once the parts are on. |
| Rommies, Stage 3 (hybrid / custom) | Custom work; limited local data | **R9,775 incl VAT** (2026) | Few owners have done it. Needs hybrid turbo and supporting parts. |
| **Avon Tuning** (UK) off-the-shelf maps | Published UK claim for a 1.4 Boosterjet: 129 → 155 hp, 235 → 300 Nm (Stage 1). See image below. | Not reported | Early maps used locally. Owners say Avon would not customise maps, and its Stage 1 ran rich on a decat system. |
| **Revlimit** (custom maps) | Custom Stage 1/2 from late 2022. Reported as the newer master tuner Rommies moved to. | Not reported | Owners say custom maps fit SA fuel and altitude better. Data is still thin. |
| **CTC Performance** (UK) Stage 1 | Stage 1 with its own hardware. Stage 2 changes mainly boost-control and timing. | Not reported | Well-researched. Owners say its power comes in later than Avon's and carries a little more higher in the rev range. |
| **Celtic Tuning** (UK; SA branch in Meyerton) | Stage 1 "souped-up" at about 1.2 bar (about 126 kW wheel, 2026 claim). Stage 2 = hybrid tune. Stage 3 = custom turbo with built motor. Reported MAP-based tune (MAF unplugged). | Not reported | Strong overseas record on the 33. Local owners who used Celtic for hybrid or Stage 2 builds describe strong power, but published dyno data is limited. Launch control (manual) claimed. |
| **ATM Chip Tuning** (Killarney Gardens, Cape Town) | Stage 1 and a "mild" Stage 2 | R3,500 on special; R5,000–R5,500 normal (2024) | Main Cape Town tuner. Mixed: some early auto-map problems, reportedly improved since. Some Golf/ST owners rate it lower. |
| **AutoPitStop** (Riversands, JHB) | Stage 2 "K-spec" style map; has tuned 33s | Not reported | Recommended by local owners as a JHB option. |
| **Thanas Tuning** (Boksburg) | Manual-focused | Not reported | Only one 33 known to have been tuned there (as of 2025). |
| **Kinetic Garage** (Durban) | Custom map tuned on the dyno | Not reported | One Durban owner very happy with a custom map on the dyno (2022). |
| **Kspec Performance** (Ballito) | Custom map | R4,500 (2022) | No owner reports found. |
| **Haddu Performance** (Mexico, remote) | ECU tunes, TCU (auto gearbox) tune, launch control (manual) | TCU tune about R6,000 (2026 estimate) | Only known TCU tuner for the auto. Owners report mixed results, and a local tuner must load the file. |
| **Boost Zone México** (remote) | ECU Stage 1 to big turbo, TCU, launch control (manual), pops and bangs | Not reported | New promotion (2026). No local owner reviews yet. |

![Avon Tuning Stage 1 claim page for a 1.4 Boosterjet](img/IMG-20250824-WA0037.jpg){ width="320" loading=lazy }
/// caption
Avon Tuning's published Stage 1 claim for the UK 1.4 Boosterjet: 129 → 155 hp and 235 → 300 Nm. These are manufacturer figures, not dyno results.
///

!!! note "Map lineage"
    Rommies' early maps came from Avon. From late 2022 the custom work moved to Revlimit. Several owners say Stage 1 maps from before about 2022 carry the old ECU fuel-sensitivity parameters (see the known-issues section below), so the base map matters as much as the tuner.

## Piggyback devices

Owners overwhelmingly recommend a full ECU flash over a piggyback unit. The main reasons given are that the factory ECU keeps its safeties and adapts to the piggyback, and that a piggyback reads only a few channels.

| Device | Reported claims | Price reported | Community verdict |
|---|---|---|---|
| **Race Chip** | One owner's figures (2025): 104.2 kW / 244 Nm stock → 114.7 kW / 262 Nm with the chip | About R9,000 delivered (2024) | Mostly negative. Owners call it an expensive paperweight that the ECU overrides. One Durban owner is happy with about +10 kW. |
| **Unichip** | Plug-in piggyback | Not reported | Negative. Owners say the ECU's adaptation fights it. Mostly seen on older cars. |
| **HKS Power Editor** | Member plan lists about +15–20 hp "safe" (2025) | Not reported | Conflicting. One owner says it does not work on SA ECUs. Another sold one to fund a full tune. |
| **Blitz throttle controller** (via RHD Japan) | Throttle response only | Not reported | Not recommended. Owners suggest a Stage 1 map instead. |

[HKS Power Editor product page](https://www.hks-power.co.jp/en/product_db/electronics/db/21016) · [Blitz throttle controller (RHD Japan)](https://www.rhdjapan.com/blitz-throttle-controller-series-power-thro-power-throttle-controller-zc13s-zc33s-wb42s.html)

## What owners report

### Measured power (wheel unless noted)

| Setup | Power | Torque | Notes |
|---|---|---|---|
| Stock, same owner's dyno | 106 kW | 248 Nm | Wheel figures, 2026 |
| Stock + downpipe + exhaust | 109 kW | 255 Nm | Same owner, 2026 |
| Stage 1 (after downpipe) | 123 kW | 300 Nm | Same owner's sequence: stock → downpipe → Stage 1, 2026 |
| Stage 1 + 63 mm downpipe + full exhaust | 110 kW | 250 Nm | One dyno, 2022. The owner thought the torque figure was overstated. |
| Stage 2 with supporting mods (Cape Town owner's dynos) | 126–130 kW | 300–315 Nm | Two dynos, 2024. Dyno type affects the spread. |
| Full bolt-ons, stock turbo, Stage 2 | 132 kW (126 kW with stock intercooler) | 310 Nm | Owner's dyno, 2024 |
| Hybrid turbo + Stage 2 | About 140 kW crank | Not reported | Owner's estimate, 2023 |
| JP turbo + Stage 3 software, 1.55 bar | 165 kW engine | 320 Nm engine | Posted by the shop for a customer's car (Nov 2026), 95 octane. The car came in on Stage 1 with the stock turbo and had the JP fitted days earlier. Best run 164.5 kW and 321 Nm. Supporting parts: exhaust, intake, boost pipes, intercooler. |

!!! note "Claims versus dyno"
    Tuner claims cluster at **115–120 kW and 280–300 Nm** for Stage 1, and **120–130 kW** for Stage 2. Owner dyno results are wider, from about **110 kW** to **126 kW** at the wheels. Owners say the difference is mostly dyno, correction factor and car condition.

- **Stock baseline:** factory quote is **103 kW** (crank). Owner dyno results for stock cars range from about **104 to 119 kW**, so treat any single stock figure with care.
- **Boost:** stock is about **0.9–1.0 bar peak** (about 0.6 bar sustained). Stage 1 peaks reported at **1.2–1.5 bar** depending on tuner and gauge. Owners say the stock turbo is comfortable to about **1.4 bar**, and some say it can handle about 1.6 bar with ethanol or octane booster. Gauges may show absolute rather than relative pressure, which confuses comparisons.
- **Heat soak:** one owner on stock intercooler reported boost being pulled after about **one minute** of full throttle on the highway. Owners say an intercooler removes that limit (see [Intercooler & cooling](intercooler.md)).
- **Torque shape:** several owners report a **low-end dip around 2–3k rpm** with Stage 1 plus a downpipe. Stage 2 is reported to smooth it. Owners disagree whether it comes from the downpipe, the map or both.
- **Fuel economy:** one owner saw about **6.2–6.5 L/100 km** after Stage 1, against **7.6 L/100 km** stock (2022). Others report no change, or worse economy after stage 2 with heavy throttle. Ethanol and driving style have a large effect.
- **Stage 1 vs Stage 2 (same tuner):** owners say peak power is similar, but Stage 2 has more timing advance and slightly more boost, so more area under the curve.

### Disagreements to note

- **Is a stock intercooler enough for Stage 2?** One tuner said it was. Most owners say an intercooler is needed to avoid heat soak and detonation.
- **Does a Stage 1 map suit a downpipe?** Stage 1 is built for stock hardware. Owners report low-end loss and rich running with a decat downpipe on the stock map. A few say a Stage 1 with a downpipe-aware map worked well.
- **Is a 63 mm downpipe better than 57 mm?** Some owners say 57 mm is the best fit for the stock turbo, with 250–300 hp. Others say 63 mm only pays off with a bigger turbo. No owner has published controlled data.

## Dyno results: how to read them

- Use the **same dyno before and after**. Several owners report the same car reading **10 kW or more** apart on two dynos.
- **Traction control** is usually switched off for a dyno. Some owners run with TCS on and clear the light afterwards. Dyno tuners generally insist it is off.
- **Automatic cars** do not dyno well. The gearbox shifts or downshifts on the roller, and owners often get unusable curves. Some tuners hold the car in 4th gear; others don't.
- **Ambient correction** matters. Coastal runs read higher than the Highveld, and some dynos show engine-corrected and wheel figures side by side.
- Local dynos reported by owners: Dynotech (Brackenfell, Cape Town), a dyno at a Bosch service centre in Randburg used by Rommies, Gorilla Pit (JHB), and a dyno in Ottery (Cape Town). Dyno runs were reported at about **R150–R200 for two runs** (2022 and 2024).

![Rommies dyno screen with two runs on the same day](img/IMG-20260710-WA0032.jpg){ width="360" loading=lazy }
/// caption
Dyno screen from Rommies' dyno, two runs about 30 minutes apart. Solid and dashed lines are the two setups compared by the owner who posted it (intake, intercooler and 57 mm downpipe/exhaust against intake, intercooler, stage 1 and stock exhaust). Peaks on screen are about 130 kW and 276 Nm, engine-corrected.
///

## Warranty, detection and insurance

- Most owners say **Suzuki does not check for ECU flashes** and that the car can be flashed back to stock before a claim. Some dealers are reported to be stricter, and the tuner's flash-back has a cost.
- A few owners say the ECU logs changes permanently and can be read. Others doubt dealers have the tools or the time to check.
- Owners note that a claim is judged on the **type of failure**, and the insurer or dealer must show a mod caused it. Some owners say that makes a clean claim possible even on a tuned car.
- Insurance: owners report most insurers cover modified cars **if you disclose the mods**. Some insurers decline, and some owners say assessors look harder at non-standard parts.
- Dealers have reflashed ECUs for the boost fault (see below), so dealers do work on tuned cars, though policies differ by branch.

## Installation notes & gotchas

- **ECU removal:** owners use a Blitz guide with photos. Tools reported: a number 12 spanner for the wipers, a number 8 for the ECU bolts and a number 10 for general use. Removing the windscreen-cowl and fender trims is the slow part. The ECU is held by two clip-in harness terminals. Disconnect the battery first and don't bend pins on refitting. One owner reported no fault codes afterwards.
- **Flashing access:** owners say SA-spec ECUs **cannot be flashed over OBD**. Tuners connect to the ECU pins, either in the car or on the bench. Accounts differ on whether removal is always needed, so ask your tuner.
- **Battery disconnect:** clears adaptations. Owners report the car feels sluggish for a few days afterwards while the ECU relearns. A recall vacuum-pump visit does not reset the ECU unless the battery is disconnected.
- **Decat:** the post-cat lambda (bank 1 sensor 2) is usually coded out by the tune, or a cat-fooler is fitted. Without a tune, owners report running rich. A high-flow cat restored low-end torque for one owner after a decat.
- **Octane and ethanol:** some tuned maps are written for higher octane (one Avon map listed high-octane fuel). Owners say SA 95 can behave closer to 93, so octane booster and E10 or E15 are common. Some owners add E95 at 3–5 L per tank. Owners report octane booster costs about **R200–R400 per tank** (2023 estimate). Past E20 the map may need a change.
- **Bad fuel:** several owners report boost faults after a tank of poor fuel. The usual fix is a fresh tank from a different station, plus an injector cleaner or octane booster.
- **Spark plugs:** stock NGK plugs are heat range 7 (one stock part number listed as ILZKR7D8). Some tuned owners fit one step colder (HKS, heat range 8) for hot climates. Others see no difference.
- **Clutch:** owners report the stock clutch is fine on Stage 1. Slip is reported above about **300 Nm**. Stage 1 clutches are rated around **310–330 Nm**. See [Clutch](clutch.md).
- **Heat:** a turbo blanket with exhaust wrap is common. One owner noted the blanket needed trimming for an external-gate turbo. See [Turbo](turbo.md).
- **Blow-off valve:** stock valves are reported to leak over time. Turbosmart-style dual-port valves (50/50, or full recirculation) are a common alternative. Forge is a full vent-to-atmosphere valve. See [Intake](intake.md).

??? info "Known ECU and boost issues"
    - **Boost drop / limp mode** appears on some earlier ECU versions (reported around 2019–2021 builds). Owners say it is triggered by fuel sensitivity and sometimes by a hot or high-altitude drive. Suzuki reflashed affected cars by adjusting those parameters.
    - **Stage 1 maps built on an old base map carry the fault**, even after the tuner adds its own changes. Owners say the base firmware must be updated first, then the tune loaded.
    - **Some dealers can reflash ECUs** for this fault. Others say they can only replace the ECU or the wastegate. Reports vary by branch.
    - **Turbo failures** are reported rarely, mostly on Stage 2 and above. Causes are not confirmed. Suspects include oil grade, intake ingestion and surge from a blocked or weak blow-off valve.
    - **Pre-2021 integrated exhaust manifold** cracking and an early head casting defect are reported. Owners say these are uncommon.

??? info "Automatic gearbox (TCU) tuning"
    - The auto's transmission control unit (TCU) is **not tunable by local tuners**, according to most owners. Haddu in Mexico is the only team reported to have written a TCU tune, using a dongle loaded remotely. Reported cost is about **R6,000**.
    - The auto ECU tune alone gives a smoother throttle and power delivery. Owners report auto dynos are unreliable, so auto gains are mostly seat-of-the-pants.
    - Manual-only features like launch control and flat-foot shifting are not available for autos.

??? info "Launch control, flat-foot shifting and pops and bangs"
    - Launch control on manual is claimed by Celtic Tuning, Boost Zone México and Haddu. No independent owner data is published.
    - Flat-foot shifting is reported in development by one remote tuner. Owners say it is not yet available locally.
    - Pops and bangs are offered by several remote tuners. Owners note they can be harder on the engine and exhaust.

??? info "Octane, ethanol and fuel quality"
    - Owners say SA 95 is generally weaker than the octane rating suggests, so a tune built for higher octane will pull timing when run on local 95.
    - Ethanol: about **R26/L** quoted (2023), product not stated. For a 35 L tank, E10 costs about **R1 more** on 95 (2026 calculation).
    - Octane booster brands mentioned include NF Additives and a Ravenol product, which one owner said gave little octane gain. One owner estimated a race-fuel blend added about **7–10 kW** (2025). See [Fuel & ignition](fuel-ignition.md).

??? info "OBD readers"
    - Owners report most cheap Bluetooth OBD readers don't work on the SA ECU. Wi-Fi readers are the most reliable, and several owners use Motordata OBD (iOS) or SZ Viewer (PC).
    - Torque Pro and other overseas-ECU apps are reported not to work on the SA version.
    - Owners say SZ Viewer no longer supports Android logging. See [Electronics](electronics.md).

## Where to get one

- **Gauteng (JHB):** [Rommies Auto Tuning](directory.md#rommies-auto-tuning) (Lonehill/Fourways; [ratsa.co.za](https://ratsa.co.za/)), AutoPitStop (Riversands) and Celtic Tuning (Meyerton; [celtictuning.co.za](https://www.celtictuning.co.za/services/performance-stats/suzuki/swift-2017/petrol/1-4-booster-jet-103-kw-2018-ECU-remap-chiptuning/stage-1#t3-content)). Rommies is the preferred Swiftspeed tuning partner for Gauteng, according to local owners.
- **Cape Town:** ATM Chip Tuning (Killarney Gardens). Dynotech (Brackenfell) is the usual dyno.
- **KZN:** Kinetic Garage (Durban) and Kspec Performance (Ballito). Some owners outside Gauteng have sent their ECU to JHB for a flash, though a few worry about warranty and local fuel.
- **Remote / overseas:** Haddu Performance (Mexico) for TCU work, and Boost Zone México for ECU and TCU. Overseas maps (CTC, Avon) are available through the local tuners, not directly.

![Remote tuner promotion listing ZC33S services](img/IMG-20260320-WA0088.jpg){ width="300" loading=lazy }
/// caption
A remote tuner's promotional post listing ZC33S services: Stage 1 to big turbo, launch control (manual only), TCU tuning and pops and bangs. These are the tuner's own claims, not verified by owners.
///
- **Hybrid turbo:** Fastec (fitment through Rommies). Reported around **R10k** for the turbo alone, excluding labour, fluids and tuning (2025). Imported JP turbos reported around **R13.5k** before shipping and duties, or about **R20–22k landed** (2026). See [Turbo](turbo.md).
- **Stage 2 parts cost:** see [Intercooler & cooling](intercooler.md) and [Exhaust](exhaust.md). Owners consistently say to budget for a Stage 2 tune and a retune after any hardware change.

---
<small>Based on community discussion from 2021–2026. Prices and availability change, so confirm with the vendor. Tuner claims are marked as claims; owner dyno figures are as reported and not independently verified.</small>
