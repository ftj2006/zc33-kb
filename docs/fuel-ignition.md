---
tags:
  - Engine & Power
  - Ownership
  - Stage 1
  - Stage 2
---

# Fuel & ignition

!!! abstract "In short"
    - **The OEM NGK ILZKR7D8 iridium plug** (replace at 60,000 km) is the baseline. Stock and Stage 1 owners mostly keep it. Boosted cars are commonly moved to a **one-step-colder plug, usually the HKS MR40XLZ (NGK 8 equivalent)**.
    - **95 RON** is the only grade owners recommend. **Ethanol** and **octane boosters** (NF, Ravenol) are the common ways to add headroom. Ethanol is the cheaper option, and most owners run **E10 to E20** blends. E85 needs custom tuning.
    - Most performance claims are **anecdotal**. The only dyno data posted are a 2026 hybrid-turbo run and a couple of stock-car figures.
    - The biggest real cost is **plugs at the 60k service**. Franchise dealer quotes among owners differed by about R1,500, and importing plugs has often been cheaper.
    - Boost loss, hesitation and misfire complaints are usually traced to **fuel quality first**. Owners' usual first fix is an injector cleaner or ethanol, then a sustained highway cruise.

## Do you need it? Which setup

| Your setup | Community view |
|---|---|
| Stock, daily driving on 95 | OEM ILZKR7D8 plugs are fine. Change at 60,000 km. Booster or ethanol is optional. |
| Stage 1 | OEM heat range is generally considered adequate. Some owners fit a colder plug "to be future-proof", but no one has posted measured gains. |
| Stage 2 (intake, exhaust, intercooler, more boost) | Most owners move to **heat range 8** (HKS MR40XLZ or the NGK 8 equivalent). Booster or ethanol is common. |
| Hybrid turbo / about 1.5 bar or more / track | Heat range 8 is the usual choice; a few run 9. Owners say octane headroom helps a tune run more boost safely. Injector and fuel-supply upgrades are mentioned at this power level. |
| E85 or drag-only | Not for the stock ECU. Owners and tuners say E85 needs custom tuning. |

!!! tip "Tune first"
    Several owners say the Stage 1 tune gives the most per rand. Plugs, ethanol and boosters support the tune. They don't replace it.

## Spark plugs

### Options compared

| Plug | Key specs | Price reported | Community verdict |
|---|---|---|---|
| **OEM NGK ILZKR7D8** (iridium) | Gap **0.7–0.8 mm** (official service spec). Replace at **60,000 km**. Heat range disputed (see notes). | Dealer quotes **R1,700–3,600 ex VAT** (2024–26), with wide variation between franchises. Imported set **~R1,500–1,600 all-in** (2025–26). Suzuki Marine about **R580 per plug** (2025). | Baseline. The majority view is that it is fine on stock and Stage 1. Importing is the cheapest route. |
| **HKS Super Fire Racing MR40XLZ** (50003-MR40XLZ) | Heat range **8**. Reported as NGK-equivalent, and understood to be a rebadged NGK racing plug. | About **R400 each** via RHD Japan (2024). Set landed from Amazon Japan about **R2,000** (2026). | **Most-cited upgrade** for boosted cars. Owners report a cleaner spark and smoother top-end. No measured gain posted. |
| **HKS MR45XLZ** (50003-MR45XLZ) | Heat range **9**. Equivalent to NGK 9. | Similar to MR40 (2024). | Split. A few owners run it on tuned cars and say it "runs much nicer". Others say it is too cold for mostly low-rpm driving, or for a TD02-class turbo at moderate boost. |
| **NGK 91975 R2556G-8** (racing plug) | Heat range **8**. The NGK part the HKS MR40XLZ is understood to be based on. | About **R700 each** (2024). | Same as MR40. Owners say the HKS badge is cheaper for the same part. |
| **NGK nickel / basic plugs** (e.g. Goldwagen range) | Nickel electrode, no iridium. | About **R800–900** for a set, reported in 2024 alongside a water pump, so the plug-only price is unclear. | Not recommended for this engine. Owners say they won't reach 60,000 km the way the iridium plugs do. |
| **Copper plugs** | Cheapest option. | Low cost (no firm figure posted). | Mostly discouraged on the K14C. One owner reported power loss and higher consumption after a dealer fitted copper. Another owner argued a copper plug of the same spec should be fine. |

![Service schedule excerpt listing the NGK ILZKR7D8 for K14C engines](img/IMG-20260728-WA0074.jpg){ width="360" loading=lazy }
/// caption
Official service-sheet excerpt. The K14C entry lists NGK ILZKR7D8 as the standard spark plug.
///

### Heat range notes

- **Stock heat range is disputed.** The part number suggests heat range **7** to some. Owners who pulled the OEM plugs reported an **"8" marking** on them. Most now treat the OEM plug as the baseline, and the upgrade question is whether to go one step colder.
- **HKS naming:** MR40XLZ = step 8, MR45XLZ = step 9. Several owners note that the HKS plugs are NGK-made, so the choice is mostly about price and where to buy.
- **Why colder:** owners say boost and sustained high-rpm driving raise plug temperature, so a colder plug is safer on a tuned car. The counter-argument is that a plug that is too cold can **foul** on long low-speed or low-load driving.
- **Gap:** OEM is 0.7–0.8 mm. Some owners run 0.8 mm for more power on heavily modified cars. One set was gapped at 0.6 mm for a boosted build. Gap advice is opinion, not measured.

### What owners report

- **Performance:** no owner has posted a before-and-after dyno for plug changes. Descriptions are subjective: "revved cleaner", "smoother from about 3,500 rpm under load", and "less like sandpaper".
- **Condition at interval:** OEM plugs removed at about 25,000–30,000 km were described as "used". One car's plugs were found **rusted above the nut** at 60,000 km, which owners attribute to them not being changed since around 30,000 km.
- **Interval:** the OEM interval is **60,000 km** and most sources agree on it. Some owners change plugs **every second service (around 30,000 km)** as a precaution on a modified car. Others point out that a plug that goes into the chamber is a serious failure, so the extra cost is a sensible trade.

!!! success "Factory plug, ignition and fuel specs (Suzuki service manual, K14C)"
    - **Plug:** NGK ILZKR7D8 (iridium). Air gap **0.7-0.8 mm**. The manual says not to touch the centre electrode and **not to clean or re-gap an iridium plug**. Replace it if the gap is out of range.
    - **Compression:** standard 1,500 kPa (15 bar, 217 psi), limit 1,200 kPa (174 psi), at most 100 kPa difference between cylinders. Test warm, with the INJ DRV fuse out, throttle open, cranking at 200 rpm or more.
    - **Fuel system:** direct injection with a high-pressure pump. Torques: delivery pipe bolt 25 N·m, high-pressure pipe union nut 33 N·m, high-pressure pump bolts 13 N·m. Fuel pressure is held by a regulator inside the in-tank pump, so it cannot be tested on its own.
    - **Pump check:** with the filler cap off and ignition on, you should hear the pump run for about 2 seconds.

## Octane boosters and ethanol

### Octane boosters compared

| Product | Key specs | Price reported | Community verdict |
|---|---|---|---|
| **NF Super Street** (yellow bottle) | Octane booster with injector cleaner. Sold as "rated 4 octane" by one owner. | Not reported. | Popular for daily use. One bottle per full tank (about 37 L) is the usual dose. Some top up about every 3 months. |
| **NF Ultra** | Stronger booster. | Not reported. | Used for track days, often combined with ethanol. |
| **NF Fuel Enhancer** (5 L) | Booster and enhancer. About 1 L per full tank. | **R350** for 5 L (2025 listing). | Owners call it more cost-effective than the Super Street. |
| **Ravenol Octane Booster** | Claimed to add up to about 8 points (0.8). | Not reported. | Weaker than NF by one owner's estimate. Two owners reported minimal gain. |

![NF Fuel Enhancer 5 L price listing (2025)](img/IMG-20251113-WA0062.jpg){ width="360" loading=lazy }
/// caption
Retailer listing for NF Fuel Enhancer, 5 L, R350 (2025). One owner adds it before filling so it mixes.
///

Owners vary: some add a booster every few tanks, others only before track days. Estimated cost is **R200–400 per tank** (2023). Prices move with stock and time, so confirm before buying.

### Ethanol

| Use | What owners report |
|---|---|
| **E10 "ish" (about 3–5 L per tank)** | Most common daily approach. A member calculated that E10 in a 35 L tank costs about **R0.98 more** than 95 ULP, or **R2.28 more** than 93 ULP (2026). |
| **E15 to E20 (about 5 L per fill)** | Used for track events and hot weather. One owner says the car "can't really adapt past about E20" without a fuelling upgrade. |
| **Pure ethanol (95 to 96 %)** | Sold locally as **Sasol ethanol 95/5** (95 % ethanol, 5 % IPA). A quote of **R660 for 25 L** (2023) was reported. |
| **E85** | Not recommended on the stock ECU. Owners say it needs custom tuning and it runs the engine hotter. |

- **Ratio:** E10 is the level the owner's manual is said to allow (per owner reading, 2024). Suzuki UK's E10 guidance is at [cars.suzuki.co.uk](https://cars.suzuki.co.uk/driving-guides/e10-fuel-guide/).
- **Cost:** owners consistently say ethanol is cheaper than a booster per tank, but not cheaper than 95 pump fuel.
- **Consumption:** one owner says ethanol **increases fuel use** noticeably. The ECU may run a richer map on it. It is not confirmed whether the ECU detects ethanol content.

## What owners report

- **Stage 3 JP-turbo dyno (Nov 2026):** a supplier posted the result for a customer's car on **95 octane only**, at **1.55 bar**, with exhaust, intake, boost pipes, intercooler, a JP turbo and five revisions of Stage 3 software. The printout reads **164.5 kW at 6,174 rpm** and **321 Nm at 4,134 rpm** on the best run (engine power, ambient-corrected), quoted as 165 kW and 320 Nm. A second run on the same graph shows about 156 kW and 304 Nm. The poster says timing was deliberately conservative.
- **Stock-car dyno (2026):** one owner reported about **95 kW at the wheels**. That is about **103 kW at the crank** if you allow the roughly 8 % drivetrain loss the owner assumed. Another owner's stock dyno read "119", with units not stated.
- **Boost on stock turbo:** owners quote stock boost at **0.9–1.0 bar**. One owner claims the stock turbo handles **1.4 bar** without issues, and up to **1.6 bar** if the tune is built for ethanol or booster.
- **Octane and tune:** owners and tuners agree that a tune for higher octane will make the ECU **retard timing for safety** on 95, which costs power. Local 95 is commonly described as weaker than its rating. One owner estimates it is closer to 93.
- **Ethanol effect:** owners report a "noticeable" or "slightly better" difference in boost and response, mainly on hot days. No one has posted a logged comparison.
- **Booster:** one owner reported a slight pre-ignition ping on boost after adding a booster. They suspected poor mixing in the tank.

??? info "Coil packs"
    Owners have fitted **aftermarket "R8-style" coil packs** (one owner cited the APR design). They describe the car as "smoother across the rev range", with no measured gain.

    - One owner reports **issues with stock coils** after a boost increase. The new coils, plus a fresh HKS plug set gapped at 0.6 mm, resolved it in their experience.
    - Some owners link coil and plug upgrades to running boost and timing. Others felt no difference on a mild tune.
    - Coil packs sold through overseas marketplaces may be subject to **customs duties of up to 100 %** on top of VAT, according to one owner's warning. Another member has never been charged more than standard duty. Landed cost can end up close to a Forge intercooler.

??? info "Injectors and ticking noise"
    - Owners say the first few steps for a **boost or power loss** on a modified car are: clean the injectors (booster or injector cleaner), drive at a steady highway cruise for several km to relearn the fuel trims, and check vacuum lines.
    - One owner who adds a booster every few months says it helps keep the injectors clean. This is opinion.
    - **Ticking** from the top end was attributed by one owner to hydraulic lifters, which they said is normal unless it gets louder. Another said injector tick is normal too. A misfire would point to a fault.
    - Upgraded injectors are mentioned at Stage 2.5 and above. One owner said upgraded injectors, a larger turbo and a tune were needed together.

??? info "Fuel pump, recalls and post-lock pump noise"
    - A fuel pump that runs for a few seconds after locking the car was reported as normal. An owner was told by a UK forum that it is the **evaporative (vapour recovery) pump**, which has a slower, louder sound.
    - A **vacuum pump recall** was completed on some cars. One owner's VIN appeared on a separate **fuel pump** recall notice, but the manufacturer's local customer-care line said that campaign had not yet been sent to South Africa. Check your VIN with Suzuki before assuming you are covered.

??? info "Oil and ethanol"
    One owner argues that boosters and ethanol break down oil faster, and services at 5,000 km instead of 10,000 km for that reason. This is opinion. See [Oil & fluids](oil.md).

??? info "Local calibration work (2026)"
    Rommies Auto Tuning announced in September 2026 that it had identified **additional calibration tables on the Bosch MED17.9.63 ECU**, which it says allows tunes built around South African 95 RON and local climate. It also claims more custom control for hybrid turbos and larger intercoolers at Stage 3. These are vendor claims. No independent data has been posted yet. See [Tuning](tuning.md).

## Misfires, boost loss and fuel quality

- **Fuel first:** owners say bad fuel is the **leading cause of boost issues** on these cars, especially on older ECU versions. Mixed 95 and 93 at one station was reported to cause boost problems. Changing to another station, or using a booster or ethanol for one tank, resolved it for one owner.
- **Suggested order of checks** from owners: fuel (booster, ethanol, or a different station) → injector cleaner → highway cruise → vacuum lines → spark plugs. A diagnostic check is recommended if a race chip or other tune is still installed.
- **Hesitation after a plug change:** one owner reported a dip in power after the 60k service, and a slight miss. They suspected plug gap or the wrong plug. There is no confirmed fix.
- **Stage 1+ and boost delay:** one owner reported a delay, then a jerk, then peak torque when flooring it, getting worse over about a month. A workshop diagnostic suggested checking sensors and connectors. One plug was pulled and looked acceptable. The owner had not resolved it when last reported.

## Installation notes & gotchas

- **Check the part number on the invoice.** Ask for **NGK ILZKR7D8** (or HKS MR40XLZ) by name, and check that the box matches. One owner was billed for platinum plugs but suspected copper plugs were fitted.
- **Torque matters.** One owner reported that dealership technicians **over-tightened** plugs, and that the cylinder-head plug holes showed hairline cracks. This is a single report and has not been verified.
- **Length and reach:** one owner reported power loss and higher fuel use after a dealer fitted copper plugs. One owner's view is to match the OEM reach. Another owner says a copper plug of the same spec should be fine. this is unsettled.
- **Keep the gap at 0.7–0.8 mm** unless you are deliberately changing it for a tune.
- **Save the old plugs.** One owner suggests keeping them to check the wear pattern.
- **Fuel grade:** owners say to use **95 only**. One owner put 93 in by mistake and poured in booster to compensate.
- **Dealer service plans:** plugs are part of the 60k service on the plan. Check what the plan covers, as the plug price is often the largest line item.

## Where to get one

- **Plugs (OEM equivalent):** dealers (quotes vary widely), Suzuki Marine (about R580 per plug, 2025), and imports from Amazon Japan or Black Hawk Japan (NGK ILZKR7D8 listed). Imported sets have been reported at about **R1,500–2,000 landed** (2025–26).
- **HKS plugs:** RHD Japan (about R400 each, 2024), Amazon Japan.
- **Boosters:** [NF Street Octane Booster](https://mrsensorsnspares.co.za/product/nf-street-octane-booster/) at Mr Sensors N Spares. NF Fuel Enhancer is available through Rommies.
- **Ethanol:** Sasol ethanol 95/5. Owners also buy in bulk locally, so ask owner communities.
- **Tuning and dyno:** [Rommies Auto Tuning](directory.md#rommies-auto-tuning). a local dyno is at a Bosch service centre in Randburg.

!!! note "Oil and fuel are linked"
    Ethanol and boosters change how the oil is used. Keep the oil spec in mind when you add either. See [Oil & fluids](oil.md).

For the wider picture, see [Tuning](tuning.md), [Intake](intake.md), [Exhaust](exhaust.md), [Intercooler](intercooler.md), [Turbo](turbo.md), [Reliability](reliability.md) and the [Directory](directory.md).

![Hybrid-turbo dyno printout on 95 octane at 1.55 bar](img/IMG-20261107-WA0002.jpg){ width="360" loading=lazy }
/// caption
Dyno printout from a 2026 build on 95 octane at 1.55 bar: 164.5 kW at 6,174 rpm and 321 Nm at 4,134 rpm (ambient-corrected). Other mods are listed in the section above.
///

---
<small>Based on community discussion from 2021–2026. Prices and availability change, so confirm with the vendor. Dealer and import prices are from individual quotes, not a survey.</small>
