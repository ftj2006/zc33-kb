---
tags:
  - Engine & Power
  - Stage 2
  - Ownership
---

# Turbo

!!! abstract "In short"
    - The K14C runs a **small TD02-class turbo** from the factory, at roughly **0.9–1.0 bar** boost. Owners report it runs out of steam above about **5,500 rpm**, and that is the main limit once the car is tuned.
    - The most common upgrade is a **hybrid turbo**: a local rebuild of your own unit with bigger internals. Quotes rose from about **R6.9k (2023–24)** to about **R10k (2025)**. Owners rate it the best value, but the gain is modest: roughly **+10 kW** over a stage 2 tune on the stock turbo.
    - **OEM+ (MHI-based)** units and **JP / Mamba / Garrett** units cost roughly **R20k to R40k+** and need a full supporting setup and a custom tune. Owners who run them report higher peak power, but reliability and clutch limits are debated.
    - **Turbo failures are reported regularly**, mostly between about 25,000 and 60,000 km. The causes discussed are oil (the 0W-20 vs 5W-30 debate), wastegate or boost-control faults, and fuel quality. Warranty claims on modified cars are rarely accepted.
    - Tune first, then hardware. Most owners treat a **stage 1 tune** as the best single mod for the money.

## Do you need an upgrade?

| Your setup | Community view |
|---|---|
| Stock turbo, stock or stage 1 tune | Fine for most. Boost is about 0.9–1.0 bar stock. Owners say the unit handles about 1.4 bar, and up to about 1.6 bar with octane booster or ethanol. |
| Stage 1 + intake / downpipe | Works, but a large downpipe can cause a flat spot low down, and the tune has to match the exhaust. |
| Stage 2 (intake, downpipe, intercooler, tune) | The stock turbo is the limit above about 5,500 rpm. Most owners at this stage consider a hybrid next. |
| Hybrid turbo + tune | The most common "big" upgrade. Owners say the power band moves up. Most say the stock clutch copes, though some have upgraded it. |
| Bigger than hybrid (JP, Mamba, MHI-based, Garrett) | Needs a custom tune, a full intake / intercooler / BOV / exhaust, and often a clutch check. Several owners think it is overkill for a daily. |
| Turbo has failed | A hybrid rebuild is the cheapest reliable fix. Find the root cause first (oil, wastegate, fuel) so the new unit does not fail the same way. |

!!! tip "Recommended order"
    Owners agree on the order: **tune first**, then the **intake and downpipe**, then the **[intercooler](intercooler.md)**. A hybrid only makes sense once the car already runs the stage 2 supporting mods. Owners describe the hybrid as a sensible stopgap before a proper big turbo.

!!! success "How the stock turbo works (Suzuki service manual, K14C)"
    - **Bearings:** floating metal (journal) bearings fed with engine oil through an oil union bolt with a mesh filter.
    - **Wastegate:** vacuum-operated. A vacuum pump pulls the wastegate actuator rod to close the gate when the ECM, through the wastegate vacuum switching valve (WGV-VSV), asks for boost. The gate is **open by default** and at start-up. A stuck rod or vacuum leak therefore gives low boost, which fits the reports of boost at about 0.7 bar.
    - **Air bypass valve (recirculation valve):** opened by the ECM through its own vacuum switching valve (ABV-VSV). It relieves boost from the turbo outlet to the inlet when the throttle is closed suddenly at wide open throttle, to restrain surge noise.
    - **Vacuum check:** with the engine warm and the bypass control hose connected to a gauge, the pump should read **-70 to -76 kPa** at 2,500 to 4,000 rpm after a 5-second full-throttle blip. A reading outside that range points to the wastegate, a vacuum leak, or the turbo.
    - **Inspection limits:** turbo gasket face distortion limit 0.1 mm at the cylinder head and the catalytic converter.
    - **Torques:** turbo bolts and nuts 55 N·m. Oil intake union bolts 18 N·m. Coolant pipe union bolts 23 N·m. The turbo is also water-cooled.
    - **Boost sensor:** a combined boost pressure and intake air temperature sensor sits after the intercooler.

## Options compared

Prices are as reported by owners, in ZAR incl. VAT unless stated. Quotes from 2023 are probably outdated.

| Option | Key specs | Price reported (year) | Community verdict |
|---|---|---|---|
| **Stock (OEM), TD02-class** | Factory rating 103 kW (crank). Integrated exhaust manifold, so the turbo bolts to the head. | New OEM quoted at about R30k–R42k ex VAT (2023–25 quotes). Used or replacement units about R5k–R10k (2023). | Adequate for stock and stage 1. Runs out of breath above about 5,500 rpm. Failures reported. |
| **Hybrid (local rebuild of your own unit, Fastec)** | Same housing with bigger internals. Owners asked about stage 1–3 hybrid levels for the K14C, but owners did not confirm them. | About R6,850 (2023–24), about R9k (late 2024), about R10k (2025). Seller list: R15,000 incl. VAT complete with actuator (2025). Owner-quoted: R10k if you swap your unit, R15k if you keep yours as a spare (2025). All-in with labour, gaskets and fluids about R15k–R18k (2026). | **Most popular.** Owners say it is well proven with custom tunes. Moves the drop-off from about 5,000 rpm to about 5,500–5,750 rpm. Runs a little rich on a stock stage 1 map. Peak gains are limited. |
| **MHI upgrade (TD025 base, OEM+)** | Journal bearing. Base for many rebrands (HKS, Blitz, GReddy and others). Claims about 147–150 kW. Housing slightly bigger than stock. | Turbo Direct R20,700 incl. VAT (2023). CTC about R21k before duties (2023). About R25k (2024–25). | Seen as the most reliable bolt-on upgrade. Needs a tune and an intercooler. |
| **HKS (MHI-based)** | As MHI. Kit includes fitting hardware and a free flash tool (sold via RHD Japan). | Import only. No ZAR price among owners. | Good fitment kit. Owners say it is an MHI with HKS branding. |
| **JP Turbo B250X (ball bearing, TD03-class)** | Ball bearing. One dyno, posted by the supplier for a customer's car (Nov 2026): **165 kW / 320 Nm** at 1.55 bar, engine power, full Stage 3 mods, 95 octane. [Dyno graph](#jp-turbo-before-and-after-dyno). | About R22,500 incl. VAT without fitting (2026). Earlier import estimate about R20k–R22k landed (2026). | Popular high-power option. Reliability reports mixed: one installer reported a few returns, and some owners link ball-bearing units to compressor surge. |
| **Mamba (Mambatek) TD03 10T / 12T** | TD03-class. Maker claims about 210 hp (10T) and 265 hp (12T). The 12T has a bigger inlet wheel only. Sized between hybrid and JP. | Not reported in ZAR. | positive owner feedback. Several owners rate it above JP. Needs a custom tune and full intake / intercooler. |
| **Garrett GBC20-300** | Garrett rates it 170–300 hp, 0.8–2.0 L. Needs a custom intake, boost pipes and an exhaust adaptor plate. CTC sells a flange for Garrett units. | US$932.50 excl. tax (2024). Bolt-on packages about R40k shipped (2025). | Next step for owners aiming past 250 hp. One owner estimated about 260 hp before the injectors cap out, with less lag than big Subaru turbos. Custom tune essential. |

![Turbo ID plate photographed by a member: TD02L11-025X075WDS-F3.4, part 13900-86P01-000](img/IMG-20250814-WA0064.jpg){ width="360" loading=lazy }
/// caption
Turbo ID plate photographed by a member: TD02L11-025×075WDS-F3.4, part 13900-86P01-000. Check your own unit's plate before ordering a rebuild or comparing options.
///

## Technical specifications

Only figures that appear in the chat or in manufacturer data shared there are listed. "Not stated" means nobody posted it.

| Unit | Compressor wheel (inducer / exducer) | Turbine wheel (inducer / exducer) | Turbine housing | Bearing | Rated or claimed output |
|---|---|---|---|---|---|
| **Stock (OEM)**, plate TD02L11-025×075WDS-F3.4 | Not stated | Exducer about 29 mm (derived, see note) | 3.4 cm² per the "F3.4" plate code | Journal | 103 kW (factory) |
| **Hybrid (Fastec)** | Not stated. Owners say the compressor is similar in size to the Mamba. | Exducer about 31.6 mm (stock plus 2.6 mm, derived) | Stock housing. Owners say it cannot go bigger on the wheel because the housing is small. | Not stated | About 142 kW on a Rommies map. Celtic quoted 160 kW at the crank (150 kW "more realistic" locally). |
| **MHI upgrade TD025LL1b-03×09HE1T-3.4** (part 49S73-A0000; HKS, Blitz and GReddy versions are rebrands) | **34.6 mm / 44 mm**, cast HE1T wheel | **37 mm / 34 mm**, material 713C | 3.4 cm² area, 22 mm wastegate port, D5S material | Journal | 200 hp / 149 kW peak (manufacturer sheet) |
| **Mamba (Mambatek) TD03 10T / 12T** | Not stated. Between the hybrid and JP in size, with a compressor wheel close to the hybrid's. The 12T has a bigger inlet wheel only. | Not stated | Not stated | Not stated | Maker claims 210 hp (10T), 265 hp (12T). One owner puts it at about 230 hp. |
| **JP Turbo B250X** (TD03-class) | Not stated | Not stated | Not stated | **Ball bearing** | About 230 hp according to one owner. One dyno (a customer's car): 165 kW at 1.55 bar. |
| **Garrett GBC20-300** | Not stated | Not stated | An owner reports a 0.49 A/R turbine housing on a similar Garrett build | Not stated | Garrett rates 170–300 hp. One owner estimates about 260 hp before the injectors cap out. |

!!! note "How the stock and hybrid exducer sizes were derived"
    Owners said the hybrid's turbine exducer grows by about 2.6 mm over stock, against 5 mm for the MHI upgrade. With the MHI's 34 mm exducer from the manufacturer sheet, that implies a stock exducer of about 29 mm and a hybrid of about 31.6 mm. This is simple arithmetic from chat figures, not a measured value, so treat it as approximate.

**What the manufacturer's charts show (MHI upgrade vs stock):** the sheet overlays the stock Swift turbine on the upgrade's maps. Reading the curves off the chart, the stock compressor peaks at roughly 3.2 pressure ratio and runs out of flow around 0.10 m³/s, while the upgrade's efficiency island extends to roughly 3.6 and about 0.12 m³/s. On the turbine side the upgrade flows noticeably better across the whole expansion range (peak flow parameter about 0.87 against about 0.78 for stock). These are approximate readings of a printed chart, shown to give the direction and rough size of the gap rather than exact numbers.

!!! info "Why the turbine exducer matters"
    A tuner in the group described the turbine exducer as "the main restriction in making more than 130 kW on the stock turbo". Owners add that a larger exducer costs some low-rpm response. Journal-bearing units (stock, MHI) are described as more robust and serviceable than ball-bearing ones, which suits the reliability reports on JP units. All the Japanese upgrade turbos use the same TD02-sized frame; only the inducer and exducer sizes change.

## Performance rating

A rating of how much each option can add, **relative to a stock turbo on a Stage 2 map (about 132 kW)**. Five stars is the highest potential found in the chat. Where only a maker's claim or a single owner's figure exists, the confidence column says so. Nothing here is a lab measurement.

| Option | Improvement | Evidence in the chat | Confidence |
|---|---|---|---|
| **Stock turbo, Stage 1 / Stage 2** | Baseline (stage 1 about 126 kW, stage 2 about 132 kW) | Rommies and owner dynos. Power tapers off above about 5,000–5,500 rpm. | High |
| **Hybrid (Fastec)** | ★★ (about +10 kW, to about 142 kW) | Rommies quoted 142 kW. Owners report it holds boost higher in the rev range and keeps climbing above 4,000 rpm, but "doesn't add massive power" over stock Stage 2. Cheapest step. | Medium. Several owners, but few posted dynos. |
| **MHI upgrade (HKS, Blitz, GReddy)** | ★★★ (about 149 kW claimed) | Manufacturer peak of 149 kW. One owner ranked it above the hybrid and below Mamba and Garrett. No owner dyno was posted. | Medium-low. Maker claim only. |
| **JP Turbo B250X** | ★★★★ (about 165 kW measured) | One dyno, from a customer's full Stage 3 car, posted by the supplier. One owner also quoted about 230 hp. Reliability reports are mixed. | Low. One dyno. |
| **Mamba TD03 10T / 12T** | ★★★★ (about 230 hp quoted; maker claims 210–265 hp) | No local dyno posted. Owners rate it above JP for reliability and sizing, and one owner described its sizing as sitting between the hybrid and JP. | Low. No local dyno. |
| **Garrett GBC20-300** | ★★★★★ (about 260 hp estimated; 100–200 km/h in about 5.8 s reported) | One owner's estimate and one reported time. Requires a custom intake, boost pipes and an adaptor plate, and the injectors become the limit. | Low. No dyno posted. |

Owners also note that **a bigger turbine side matters more than a bigger compressor**, that every turbo above the hybrid needs a **custom dyno tune**, and that the **clutch** is the weak link above about 300 Nm (see [Clutch](clutch.md)).

## Dyno results by turbo

Every turbo option below, with the dyno evidence that was posted for it. Figures mix engine power and wheel power, and different dynos read differently, so compare within a row more than between rows.

| Turbo | Dyno evidence in the chat | Result | Graph |
|---|---|---|---|
| **Stock turbo, Stage 1 and 2** | Several owner dynos. A Stage 1 car on the stock turbo was run at a Rommies dyno in Nov 2026 (engine power). | Stage 1 about 126 kW. Same Nov 2026 run: **128.2 kW at 4,679 rpm, 314 Nm at 3,502 rpm**. Stage 2 with upgraded intercooler about 132 kW, 310 Nm. | [Stock-turbo Stage 1 graph](#jp-turbo-before-and-after-dyno) below, and a [Rommies dyno comparison on the intake page](intake.md#reference-photos) |
| **Hybrid (Fastec)** | No graph posted. A tuner's list of typical results gave 142 kW for a hybrid. An owner estimated about 140 kW at the crank in 2023. | About 140–142 kW. Dyno type not stated. | None posted |
| **MHI upgrade (HKS, Blitz, GReddy)** | None. The maker's data sheet claims 149 kW peak. | Not measured in the chat | None posted |
| **JP Turbo B250X** | One dyno, from a customer's car at a Rommies dyno, 95 octane, 1.55 bar, engine power, 5 revisions of Stage 3 software. | **164.5 kW at 6,174 rpm, 321 Nm at 4,134 rpm** (best run). Second run about 156 kW and 304 Nm. | [JP turbo dyno graph](#jp-turbo-before-and-after-dyno) below |
| **Mamba TD03** | None. Makers claim 210–265 hp. | Not measured in the chat | None posted |
| **Garrett GBC20-300** | None. One owner estimated about 260 hp. | Not measured in the chat | None posted |

### JP turbo before and after dyno

What appears to be the same car on the same dyno, a few days apart. The shop posted the first run as a Stage 1 car "in for some more modifications", then the second after a **JP Turbo B250X** was fitted with a Stage 3 map. The shop did not say outright that it was the same car, so treat the comparison as likely rather than certain. The car also had an exhaust, intake, boost pipes and an intercooler. Both graphs are engine power, ambient-corrected, 95 octane for the second run.

<div class="grid" markdown>

![Dyno graph before: Stage 1 with the stock turbo, 128.2 kW and 314 Nm](img/IMG-20261102-WA0064.jpg){ width="300" loading=lazy }
![Dyno graph after: JP Turbo B250X with Stage 3 software at 1.55 bar, 164.5 kW and 321 Nm](img/IMG-20261107-WA0002.jpg){ width="300" loading=lazy }

</div>

**Left (2 Nov 2026):** Stage 1, stock turbo, **128.2 kW at 4,679 rpm and 314 Nm at 3,502 rpm**. **Right (7 Nov 2026):** JP turbo, Stage 3 software, 1.55 bar, **164.5 kW at 6,174 rpm and 321 Nm at 4,134 rpm**. That is about **+36 kW (+28%)** at the peak, but only **+7 Nm** of peak torque. The JP's gain comes mostly from keeping power up to the redline. The dotted line on the right-hand graph is a second run at about 156 kW and 304 Nm.

## Reference photos

Photos shared by owners, so you can recognise the parts.

<div class="grid" markdown>

![A hybrid turbo (stock housing with bigger internals) on a workshop bench, offered for sale](img/IMG-20251004-WA0019.jpg){ width="300" loading=lazy }
![A second hybrid turbo with a steel ruler for scale, offered for sale](img/IMG-20251009-WA0012.jpg){ width="300" loading=lazy }
![Stock turbo wheel inside the manifold, finger for scale](img/IMG-20260422-WA0010.jpg){ width="300" loading=lazy }

</div>

**Hybrid units and the stock turbo.** The first two are hybrid turbos offered for sale in Oct 2025. The third shows how small the stock wheel is, which owners joke about.

<div class="grid" markdown>

![Compressor wheel on an owner's old turbo, shared to show the blade condition](img/IMG-20251219-WA0090.jpg){ width="300" loading=lazy }
![A failed turbo with its ID plate, shared by an owner after a repair](img/IMG-20260109-WA0056.jpg){ width="300" loading=lazy }

</div>

**Worn or failed units, shared by owners.** Check the blades and shaft play when a turbo is removed. See [Failures and warranty](#failures-and-warranty).

## What owners report

### Power and boost

Figures mix crank and wheel readings, and some are estimates. Treat them as indicative, not directly comparable.

| Setup | Power reported | Source type |
|---|---|---|
| Stock (factory rating) | 103 kW crank | Factory figure. One owner's dyno showed about 95 kW at the wheels. |
| Stage 1, stock turbo | 115–120 kW, 280–300 Nm | Owner estimate (2024) |
| Stage 1 + 63 mm downpipe | 123 kW, 300 Nm | Owner dyno (2023) |
| Stage 2 (stock turbo, stock intercooler) | 126 kW | Owner dyno (2024) |
| Stage 2 with upgraded intercooler | 132 kW, 310 Nm | Owner dyno (2024). The intercooler alone added about 6 kW. Another owner estimated about 120 kW at the wheels for a similar setup. |
| Stage 2 + hybrid turbo | 142 kW | Owner-reported (2026). Dyno type not stated. |
| Stage 3 + JP B250X | 165 kW, 320 Nm at 1.55 bar | Shop's dyno of a customer's car that came in on Stage 1 with the stock turbo, engine power, 95 octane (Nov 2026). Best run 164.5 kW / 321 Nm. |

- **Boost:** stock about 0.9–1.0 bar. Stage 1 peaks of 1.35–1.4 bar were logged on one JHB tune (2022). A hybrid setup held about 1.4 bar with a 1.6 bar peak (2024). A car with a faulty wastegate logged a maximum of 0.8 bar (2023).
- **Hybrid behaviour:** owners say the hybrid holds boost a little higher up the rev range. Stock boost falls away around 5,000–5,500 rpm. The hybrid pushes that to around 5,500–5,750 rpm.
- **Downpipe size:** the stock downpipe is measured at 40–45 mm (figures differ). Most owners run **57 mm** with a stock turbo, the size CTC recommends. Owners with **63 mm** and a stock turbo reported a flat spot below about 2,500–3,000 rpm and some lost low-end torque. One 63 mm owner found no problem. Owners agree 63 mm makes more sense with a hybrid or bigger turbo, but there is no shared dyno data.
- **Fuel:** several owners run octane booster or E10–E20 to allow more boost, and one tuner said 1.6 bar is safe with ethanol. One higher-boost result (2026) was run on 95 octane only. Owners also report boost cuts linked to poor fuel (see below).

### Failures and warranty

- **Wastegate / boost control:** one owner's dealer warranty report (2023) found the wastegate rod stuck open, with boost measured at 0.69 bar, out of spec. The whole turbo was replaced. Owners report dealers do not sell the wastegate actuator separately.
- **Oil and bearings:** several failures are linked to oil starvation. One owner's unit lost oil in 2024, the core unscrewed and a loose bolt damaged it. The replacement core was noisy about a year later, and a further bearing failure was reported in 2026. Several owners point to dealer-filled 0W-20. One owner estimated that most failures were on 0W-20, but this is anecdotal. See [Oil & fluids](oil.md).
- **Mileage:** reported failures are between about 26,000 and 55,000 km. A few cars with 200,000 km or more report no turbo problems.
- **Fuel and boost cut:** owners describe sudden loss of boost, sometimes with the engine light on and sometimes not. A fault code of P2263 was mentioned as a possible cause of zero boost. One owner's boost problems stopped after changing petrol station. The tuner's explanation: the ECU cuts boost when it sees too much air, high intake or exhaust temperature, too much pressure, or detonation.
- **Noise:** a whine or siren noise was reported as a sign of bearing or impeller damage, not a boost leak. In a rarer case, one owner suspected a diverter valve that was not seating properly.
- **Warranty:** dealers reportedly replace turbos only after an approved claim, which can take weeks. One owner had a unit replaced under 30,000 km. Owners report that a turbo claim on a modified car is very unlikely to succeed. A dealer bulletin reported by owners (2025) said warranty may be void if the service-plan oil is not used. The text was not seen.

### Wastegate and boost control

- The stock turbo uses an **external wastegate** with an actuator rod. The actuator adjusts in half-turns, and the gate should be open when the rod is fully extended and closed when fully retracted.
- Owners agree the wastegate setting should **not be touched** unless there is a fault. The hybrid is set up at the factory, and one owner said the car is "very sensitive" to changes.
- Some online guides show ways to make the wastegate open later for more boost. Owners advise against it.

### Blow-off and diverter valves

The factory diverter valve **recirculates** the boost back into the intake. The K14C was designed around that. Most owners use an aftermarket BOV for sound rather than power.

| Valve | Venting | Price reported (year) | Community view |
|---|---|---|---|
| **Factory diverter valve** | Recirculates into the intake | Included | Works well on stage 2 by most accounts. Some owners report the stock valve leaking or losing pressure with age. |
| **CTC / Turbosmart** | Dual-port. The spring setting controls the split. Can be set to 50/50 or full recirculation. | About R4k landed (2025–26). A used unit was offered at R2k (2025). | Most owners rate it the best all-round choice for the ZC33S, especially in full recirculation. Preload must match the boost level. One owner's spring was about 7.5 cm, too long, and the valve did not open far enough on the softest setting and triggered a fault (2023). |
| **Forge Motorsport** | 100% vented to atmosphere | R3,950 (2024 local price; same in 2025 listings). | Sound-focused. Some owners say it may give less refined drivability on a MAF car, since it dumps air already metered. Others report no problems. |
| **HKS Super Sequential (SQV)** | Vents to atmosphere (can be plumbed back) | About R2k more than Turbosmart (2024). About R3.5k (2024). | Distinctive whistle. Owners say it is mainly a noise upgrade. One unit reported a torn diaphragm and P0039 (2026). |
| **Generic / AliExpress** | Vents to atmosphere | About R721 (2024) and about R2,291 (2025) | Several owners advise against them. A stuck valve can kill the turbo quickly. |

![Forge BOV listing, R3,950 (2025)](img/IMG-20250702-WA0053.jpg){ width="300" loading=lazy }
/// caption
Forge Booster Jet dump valve as listed locally at R3,950 (2025 listing). Prices change with import batches.
///

- **Flutter vs surge:** the fluttering sound heard off throttle at low boost is normally diverter valve flutter, not turbo damage. Compressor surge is a different thing. It happens when boost has nowhere to go, so air is pushed back through the compressor. Owners link it to a valve that is too stiff or stuck, or to a blow-off or recirculation valve that has been removed or blocked. It is bad for the turbo if it keeps happening. One owner thinks a little surge adds only slight long-term wear. Owners disagree on whether it happens on or off throttle, so treat the exact conditions as unsettled.
- **Spring setting:** owners report that a Turbosmart valve that is too soft leaks boost and gives a fault code. A stiff spring causes surge. Owners suggest checking with a second person that the piston fully opens and stays shut at idle.
- **Fault code P0039 (turbocharger bypass valve circuit):** reported on 3D-printed short-ram intakes with an aftermarket BOV. One owner found an 18 mm vacuum adaptor worked and a 30 mm one threw codes. A vacuum leak or too small a vacuum reference can cause the same code.

![Vacuum reference adaptor from a 3D-printed BOV intake design: 18 mm variant recommended, 30 mm reported to throw codes](img/IMG-20260513-WA0011.jpg){ width="300" loading=lazy }
/// caption
Vacuum reference adaptor from a 3D-printed intake design. The designer uses the 18 mm variant; one owner reported engine codes with the 30 mm one. Check the vacuum tube and hole size before blaming the valve.
///

## Installation notes & gotchas

- **Turbo swap is straightforward.** The turbo sits at the front, with easy access. One owner removed one in about 50 minutes and refitted in just under two hours. Other owners say it is easier than most cars.
- **Replace the gaskets.** The exhaust gaskets are one-use. Reuse risks leaks.
- **Prime before the first start.** After a turbo swap, one owner disconnected the coil packs, cranked the engine to get oil and coolant through the unit, reconnected, and idled for about 20 minutes to top up coolant.
- **Tune after a hybrid.** A stock tune on a hybrid runs richer than ideal. Several owners say a custom tune is needed to get the most from it. Some tunes work better than others.
- **Turbo flange.** Bigger turbos need a new flange. CTC sells one for Garrett units, and CAD designs have been shared by owners.
- **Boost hoses.** Owners disagree about whether replacing boost hoses fixes a siren noise or a boost issue. The general view is that hoses are not the first place to look. Check clamps and the vacuum line first.
- **Dealer visits.** Some owners remove the BOV and intake before a dealer visit. Others argue that claiming on a modified car is unethical, and that the mods should be disclosed.

??? info "Turbo blankets and heat"
    - Owners report noticeably cooler engine bays with a generic T2/T3 blanket plus a downpipe wrap (2023–26). One owner said the bay stayed under about 100 °C with a blanket fitted.
    - **Generic T2/T3 blanket** from Takealot about R900 (2023). It is made for an externally gated turbo, so you have to cut clearance for the actuator. Wear gloves when cutting fibreglass.
    - **Forge turbo blanket** with a cut-out for the stock turbo, about £165 incl. UK VAT (2026).
    - **Funk Motorsport Mk3** blanket with a T25 internal-gate option, about R4,400+ (2025). Owners say it is good but expensive. Other owners say cheaper blankets work almost as well.
    - Reviews of cheap blankets are mixed. Some report them breaking up during install, and others say they perish over repeated heat cycles.
    - See [Intercooler & cooling](intercooler.md) for the wider heat-soak picture.

??? info "K14D hybrid is a different turbo"
    The K14D is a different engine sold in other markets. Its hybrid system uses a smaller turbo (96 kW vs 103 kW for the K14C), and the hybrid is not a like-for-like comparison. Do not use K14D figures for the K14C.

??? info "Engine and turbo sound"
    Owners describe a range of sounds from short intakes and open BOVs. Owners say a short ram intake makes the turbo and diverter valve louder. The valve sound is mostly the diverter, not the turbo. See [Intake](intake.md) for the intake side.

## Where to get one

- **Hybrid rebuild:** Fastec is the most mentioned rebuild shop, used by owners from Gauteng and Durban. Turnaround is typically one to two weeks plus the drive time. Tuning is done by [Rommies](directory.md#rommies-auto-tuning) or Celtic Tuning.
- **OEM+ and JP / Mamba / Garrett:** imported through UK, Japanese, Taiwanese and US suppliers (Turbo Direct, RHD Japan, Amazon Japan, Mambatek, Garrett). Some JP units were sold locally in 2026. See [Importing parts](importing.md).
- **BOVs:** CTC / Turbosmart (imported via Gapped Performance), Forge (via VAG Cafe or group imports), HKS (via RHD Japan or Amazon Japan).
- **Blankets:** Takealot (generic T2/T3 and titanium T2), Funk Motorsport, Forge (UK).
- **Tuners:** [Rommies](directory.md#rommies-auto-tuning) (dyno tunes, hybrid), Celtic Tuning (hybrid tune, stage 2 and 3), ATM (Cape Town), Haddu (remote tunes including the automatic TCU).
- **Rebuilds and cores:** Turbos Online, Mr Turbo.

---
<small>Based on community discussion from 2022–2026. Prices and availability change, so confirm with the vendor.</small>
