---
tags:
  - Engine & Power
  - Stage 2
---

# Intercooler & cooling

!!! abstract "In short"
    - The stock intercooler **heat soaks quickly**, especially on hot Highveld days. The ECU then pulls boost and timing, so you lose power after one or two hard pulls.
    - An upgraded intercooler is mainly a **consistency and safety mod**. Peak power gains are small (typically **+4–6 kW**), but power stays the same pull after pull.
    - Most local tuners treat it as a **requirement for Stage 2**. On Stage 1 it's optional, but owners say it's still worth having in summer.
    - The **Forge** unit is by far the most common choice among owners. It fits in the stock location, has been proven on many cars, and is available locally.

## Do you need one?

| Your setup | Community view |
|---|---|
| Stock / Stage 1, daily driving | Not required. Helps on 30 °C+ days and in traffic, but a tune gives far more for the money. |
| Stage 1, spirited / hot climate | Many owners noticed heat soak even on the stock map and fitted one for consistency. |
| Stage 2 (intake + downpipe/exhaust + IC) | Treated as **required** by most tuners. One tuner claimed it wasn't needed; members were sceptical. |
| Hybrid turbo / Stage 2.5+ / track | Strongly recommended. Some owners also add water-methanol injection. |

!!! tip "Recommended order"
    Tune first, then supporting hardware. Owners describe the intercooler as *"the most expensive mod with the least immediate reward"*. They add that after a year with one, *"you don't realise how bad heat soak was until it's gone."*

!!! success "Factory intercooler notes"
    - **Hose installation:** Suzuki specifies clamp positions of 3-7 mm and 0 mm from the hose end, depending on the joint. Degrease the mating surfaces first. Suzuki warns that oil on a hose and its pipe can let the hose slip off when boost is high.
    - **Torque:** boost pressure sensor 4.5 N·m. The intercooler grommet is a single-use part.
    - **Layout:** turbo outlet pipe, then intercooler inlet hose, intercooler, outlet pipes and hoses to the throttle body. The boost pressure and IAT sensor 2 is on the outlet side. Use it when comparing logged intake temperatures.

## Options compared

Prices are as reported by owners, in ZAR, and they move with the exchange rate and import batches.

| Intercooler | Core size (mm) | Volume | Price reported | Fit | Community verdict |
|---|---|---|---|---|---|
| **Stock (OEM)** | 690–695 × 135 × 50 | ~4.7 L | – | – | Fine for stock or Stage 1 daily use; heat soaks quickly under load |
| **Forge Motorsport** (FMINT16) | 690 × 150 × 70 | ~7.2 L (+~75%) | R13k (2022) → R14–15k (2024–26) locally; ~R14k ex-UK before shipping; used ~R8–12k | Stock location, no bumper cutting | **Most popular choice.** Proven, under 1 psi pressure drop (claimed), solid build. Includes a logo stencil. |
| **GReddy / Trust** (12090201) | 710 × 141 × 66 | ~6.6 L | ~R12k landed via Blackhawk Japan (2024), before duties | Stock location | Good alternative if importing yourself; few local examples |
| **HKS** (13001-AS002 non-safety / AS003 safety-pack) | 695 × 178 × 100 (safety: 595 × 178 × 100) | 10.6–12.4 L | ~R10k before delivery (2022), import only | Needs bumper modification | **Too big for the stock turbo.** It's sized for the HKS GT III-FX turbo kit. |
| **CTC** | Smaller than Forge | – | ~R8k before shipping and taxes (2022) | Stock location | Reasonable; CTC also uses it in their turbo-upgrade package |
| **SWK / R's Racing** | – | – | Import | – | Mentioned as better buys than cheap AliExpress units when importing |
| **Custom / local fabrication** | e.g. 550 × 180 × 65 (6.4 L) on one car | – | ~R7k quoted (2026) | Usually needs bumper clearancing | Mixed results. Several members tried local builds and went back to Forge as *"tried and tested"*. |
| **AliExpress (e.g. Worms)** | – | – | Cheap | – | Build quality looks poor; not recommended |

![Stock intercooler (left) next to the Forge unit (right)](img/IMG-20251016-WA0046.jpg){ width="320" loading=lazy }
/// caption
Stock (left) vs Forge (right): visibly deeper core and cast end tanks.
///

!!! note "Two OEM variants"
    Manufacturers quote slightly different stock core sizes (Forge: 690 × 120 × 50; HKS: 690 × 135 × 50). HKS sells separate kits for cars **with** and **without** the safety pack (radar cruise), so check which one you have before ordering an import.

## What owners report

- **Measured gains:** a full-bolt-on car (no hybrid turbo) went from **126 kW with the stock intercooler to 132 kW** with an upgraded unit (310 Nm). Tuners quote **+5–7 bhp** each for the intercooler and a full exhaust. The gains are small on their own but add up.
- **Heat soak on stock:** intake air temperatures of **58–60 °C at wide-open throttle** were logged on a lightly modified car. Another owner felt boost being cut after **about one minute** of full throttle on the highway.
- **With the upgrade:** owners consistently report the car *"feels the same on the last pull as the first"*, and that it's especially noticeable in summer and during track sessions. Several say they *can't feel* a difference on a mild Stage 1 map until the tune is revised to use the extra headroom.
- **Altitude and weather:** hot, humid days reduce boost noticeably on these cars, with or without an upgraded intercooler.
- **Tuning benefit:** a tuner can only optimise a map when intake temperatures stay stable across repeated dyno runs. With heat soak, the car pulls timing and the map can't be refined.

![Live data on a stock intercooler: intake air 30–36 °C at 27 °C ambient](img/IMG-20250828-WA0080.jpg){ width="320" loading=lazy }
/// caption
OBD live data on a stock intercooler with a short aftermarket intake: IAT 30–36 °C at 27 °C ambient, cruising.
///

## Installation notes & gotchas

**Forge kit (FMINT16):** Forge publishes its own [fitting instructions (PDF)](https://www.forgemotorsport.co.uk/?download_id=515). It is a 14-step guide with photos on every page, and it **includes full front bumper removal**. Forge's product page quotes about 1.5 hours for the job.

- **Tools:** 10 mm and 8 mm sockets, a Phillips screwdriver, a flat screwdriver or trim tool, and a hose clamp tool.
- **Bumper off (steps 1-4):** release the two plastic fasteners at the slam panel and remove four 10 mm fasteners. Remove the Phillips screw on each side of the inner arch. Raise the car, then remove the eight Phillips screws on the lower valance and two more plastic fasteners. Pull each side of the bumper outwards, starting nearest the wheel, and **unclip the fog light connectors before the bumper comes fully off**.
- **Air ducting and covers (steps 5-8):** remove the three plastic fasteners along the top of the air ducting and unclip the air temperature sensor and its wiring. From underneath, remove ten Phillips fasteners and two 10 mm fasteners from the plastic covers, then nine 10 mm fasteners on the front cover (three are under the side cover). Push in the two locating clips and take the front cover off. Remove the four plastic fasteners at the bottom of the ducting.
- **Radiator and bracket (steps 9-10):** use the supplied cable ties to hold the radiator to the slam panel and filler neck, then remove the four 10 mm fasteners on the black metal bracket.
- **Intercooler out (steps 11-12):** loosen the two 8 mm hose clamps and remove the two 10 mm fasteners that hold the intercooler.
- **Fitting (steps 13-14):** angle the new intercooler in behind the ACC bracket, loosely refit the two 10 mm fasteners, slide the hoses on and tighten the clamps, then tighten the fasteners. Reassemble by repeating steps 1-9 in reverse.

**Which pages to use:**

| Pages | Steps | What it shows |
|---|---|---|
| 1 | Tools | Tool list and the read-first warning |
| 2-3 | 1-4 | Taking the front bumper off |
| 4-5 | 5-8 | Air ducting, under-body covers and the front cover |
| 6-7 | 9-12 | Securing the radiator, the bracket, and removing the stock intercooler |
| 8 | 13-14 | Fitting the Forge unit and reassembly |

Read the guide through before you start. Forge says the engine must be cool. The guide gives no torque values.

- **Check every clamp and vacuum line afterwards.** One car showed an odd dyno curve right after an intercooler install, and the cause was a disconnected line.
- **Boost pipes popping off** (intercooler to throttle body) is a known K14C issue. It happens on stock Swifts and Vitaras too, so make sure clamps are tight and correctly seated.
- **Silicone hose kits** (e.g. CTC, ~R3.5k) are mostly cosmetic. They expand slightly less under boost than the stock hoses but don't add measurable power. Local silicone is available from suppliers such as [hot4cold](https://hot4cold.co.za/products/sfs-silicone/).
- **Oil in the piping:** owners have found noticeable oil from blow-by in the stock intercooler piping by about 8,000 km. A [catch can](oil.md) is a common companion mod.
- Dealers have quoted over R2k labour for an intercooler swap. It's a sub-one-hour job for a competent DIYer.

## Related cooling topics

??? info "Water-methanol injection"
    A few members run water-meth on hybrid-turbo cars as an alternative or addition to an intercooler upgrade. Kits are around **R10–12k**, similar to an intercooler. Methanol is ~R540 for 25 L, which lasts 3–4 weeks of enthusiastic driving.

    - Run a **50/50 water-methanol mix**; pure water doesn't cool as well.
    - **Don't inject before the intercooler**: the mix can drop out of suspension and pool in the core. Inject just before the throttle body or intake manifold.
    - Don't let the tank run dry, because the system may need bleeding.
    - Downside: ongoing maintenance, which is why most daily drivers stick with an intercooler.

??? info "Oil cooler"
    The ZC33S already has a **water-to-oil cooler** from the factory. The consensus is that an additional oil cooler is **not needed for road use**: the cars tend to run cool or take a long time to warm up. Consider one only if you see oil temperatures **regularly above 110 °C on track**. Using the correct oil grade matters more (see [Oil & fluids](oil.md)).

??? info "Bonnet / cowl seal removal"
    Some members removed the rubber strip between the bonnet and the windscreen cowl and saw lower engine-bay temperatures. Others argue it can *reduce* radiator flow, because the cowl is a high-pressure area. Results vary, so treat it as unproven.

??? info "Coolant"
    Use the correct Suzuki coolant (Super Long Life). Don't mix coolant colours, and use distilled water if you mix concentrate yourself. Plain water is fine only as a short-term emergency top-up.

## Where to get one

- **Forge Motorsport:** imported locally in batches. ask owner communities for the current importer and stock. Fitment is commonly done by [Rommies Auto Tuning](directory.md#rommies-auto-tuning).
- **GReddy / HKS / CTC:** import via Blackhawk Japan, RHD Japan, Amazon JP or CTC directly. See [Importing parts](importing.md) for landed-cost maths. Example from 2026: a **R10,130** intercooler became about **R15,144** landed after ~30% duty and 15% VAT, *before* shipping (~R3k+).
- **Custom builds:** Radiator City (custom intercoolers, radiators and surge tanks; recommended by a member who has used them for several radiator builds) or Powerflow (quoted ~R7k in 2026).

---
<small>Based on community discussion from 2021–2026. Prices and availability change, so confirm with the vendor.</small>
