---
tags:
  - Ownership
  - Engine & Power
  - Chassis
---

# Electronics & gadgets

!!! abstract "In short"
    - **On South African cars the software matters more than the dongle.** The local K14C ECU is locked to most generic apps. owners consistently use **SZ Viewer** (free, PC/Android) and **MotorData OBD** (iOS, one-off purchase). Torque Pro does not work.
    - **Cheap Bluetooth ELM327 clones are the usual reason an OBD reader "doesn't work".** Use a Wi-Fi unit from a known brand. Owners say to avoid anything under about **R400–500**.
    - **The stock head unit (SLDA) is the weak point.** It has no wireless CarPlay or Android Auto. A **wireless adapter (about R600–R900)** is the cheapest fix. A full head unit upgrade costs **about R7k–R20k** installed.
    - **Battery problems cause many "electrical" faults.** The OEM size is a **636 with a small negative terminal**. Owners typically get **2–4 years** from a battery, so check voltage before chasing sensors.

## Scanners and apps

| Tool | Platform | Price reported | Community verdict |
|---|---|---|---|
| **SZ Viewer** | Windows PC, Android APK | Free | The reference tool for ZA cars. Full fault reading and CSV logging on PC. The Android app cannot log and is no longer maintained. Developer's [ELM327 guide](https://malykh.blogspot.com/2021/04/elm327-sz-viewer.html) is detailed but needs translating. |
| **MotorData OBD** | iOS (also Android) | One-off purchase, no price given | Works on ZA cars with the Suzuki plugin. Several owners tried about 15–20 apps and this was the only one that worked without paying first. [App Store](https://apps.apple.com/za/app/motordata-obd-elm-car-scanner/id1503589009) |
| **Torque Pro** | Android | – | **Does not work** on the ZA ECU, despite working on other makes. |
| **Vgate iCar Pro (Wi-Fi)** | Any (via app) | ~R650 (2024), R900+ (2025) | the most common hardware. Owners prefer Wi-Fi over Bluetooth. [Takealot listing](https://www.takealot.com/vgate-icar-pro-bt4-0-ios-android-bimmercode/PLID95227868) |
| **iCarsoft i610 (Wi-Fi)** | Any | – | Used by one owner. Reported as discontinued. |
| **Generic ELM327 clones** | Any | Under R400 | Frequently fake. Sometimes detected by SZ Viewer, sometimes they just fail to connect. |

![Vgate iCar Pro Wi-Fi OBD adapter in its retail box](img/IMG-20250522-WA0022.jpg){ width="320" loading=lazy }
/// caption
The Vgate iCar Pro, the Wi-Fi OBD adapter most owners use with SZ Viewer or MotorData.
///

!!! note "Why Torque fails"
    Owners say the ZA K14C ECU uses a Suzuki-specific diagnostic mode that generic apps can't read. EU-spec cars use a different OBD version, so EU advice doesn't always carry over. Owners also report that most ZA cars run the 17xx software build, while the one EU-spec car checked was on 18xx. The build number is shown in the scanner app and affects what you can read.

## Head unit and phone connectivity

The factory unit is the Bosch-built **SLDA** (Suzuki Smartphone Linkage Display Audio). Owners report that wireless CarPlay and Android Auto are not available on the standard unit.

| Option | Price reported | Year | Community view |
|---|---|---|---|
| **Stock SLDA + firmware update** | Dealer or DIY USB update (cost not given) | 2023–26 | Firmware **1790 / 1791** is the target and improved stability for many. Check the version by holding the settings button. Release notes list fixes for reboots, rear camera and Bluetooth freezes. |
| **Dealer OEM replacement** | ~R20k+ quoted | 2024 | Seen as too expensive for what it adds. Reports conflict on whether the newer unit is available for the Swift Sport. |
| **Onenav Pro (installed)** | Cheaper than OEM replacement | 2024 | Recommended for local support. Built-in wireless CarPlay and Android Auto, and a full fascia. |
| **Pioneer (Makro)** | ~R7k (2026) | 2026 | Well rated locally for wireless CarPlay/Android Auto. Budget about R10k with a reverse-camera adaptor. One owner needed a Sony camera. |
| **AliExpress Android units** | ~R3k installed (one report) | 2024–26 | Poor call quality and Bluetooth issues reported. Most owners say don't. |
| **Motorola MA1 wireless adapter** | ~R620 (2024) | 2023–26 | Android only. Drops connection and heats the phone. |
| **AAWireless (original / Two)** | Not given for Two | 2026 | Owners say it is stable. Adjustable DPI and updatable firmware. Gen 2 is on sale. |
| **Carlinkit 4.0 / 5.0** | 4.0 ~R650 (2024); 5.0 ~half that abroad | 2024–25 | Wireless CarPlay and Android Auto. Cheaper overseas; check duties first. |

!!! tip "Cables and USB"
    - Owners report **short cables (around 50 cm)** work best. Some bought 50 cm cables for about R150 each (2022).
    - The **USB port is the most fragile point**. A small wiggle can disconnect the phone. Some owners replaced the cable and the phone, to no effect.
    - Some phone settings matter. Check the phone's USB mode is not "charge only", and that Google Assistant is enabled for Android Auto.
    - For iPhone CarPlay, one 2026 report says the phone needs at least one song in the music library. Bluetooth audio works regardless.

!!! warning "Wireless adapters"
    Expect the phone to run warm and drain its battery faster. Some owners see the link drop in direct sun or when there is no cell signal. Android Auto on the stock unit also disconnects when you drive somewhere unfamiliar.

??? info "Android Auto hacks"
    [AAAD](https://github.com/shmykelsa/AAAD) is an open-source tool for installing Fermata and other Android Auto add-ons. It is for advanced users and is not supported by Google.

## Audio and amplifiers

- **The stock head unit limits the sound.** Several owners say it starts to distort around volume 20. Adding external amps forces a multi-amp setup. Sound deadening is repeatedly called a must.
- **Typical build:** a Kicker Key 200.4 amp (active front stage), MTX 6.5" splits and an 8" sub. Owners say the Kicker can take speaker-level input and auto turn-on, so no line-out converter is needed.
- **Wiring:** use at least **4 gauge** power and ground for an amp. One owner's sub kit used 8 gauge. Check the [AWG wire guide](https://www.bestcaraudio.com/wire-equivalency-using-the-awg-standard-1616-isnt-8/).
- **Speaker impedance:** 3-ohm speakers draw more power than the stock radio is designed for. One owner recommends 4-ohm or higher on the stock unit.
- **Sensitivity matters more than most people think.** Each 3 dB needs roughly double the power for the same output.
- **Budget:** a pair of 6" Blam speakers was quoted at about **R3,500** (2024). One owner got a good result from stock speakers with the bass set high on the head unit, treble at zero, and a parametric EQ on the phone, with a JBL SL2 under-seat sub.
- **Head unit RCA outputs:** a 2026 listing for a newer unit shows RCA outputs, but one owner said the surrounding hardware must also be replaced.

!!! success "Factory battery and charging specs (Suzuki service manual, K14C)"
    - **Battery:** type **46B24 (JIS)**, 12 V, 45 Ah at the 20-hour rate, **295 A cold cranking (JIS)**. Owners call the OEM size "636". Check any replacement against those figures, not only the local size code.
    - **Generator:** 100 A, regulated voltage 10.6-16.3 V at 25 °C, negative ground. A reading of 12.1-14.9 V while driving, as one owner logged, is therefore inside the generator's allowed regulation range, though the upper end suggests the car was charging hard.
    - **Starter:** 12 V, 0.9 kW, rated for 30 seconds.
    - **After a battery change:** the manual says not to set ignition on for 10 seconds after connecting the battery.

## Batteries

| Battery | Price reported | Year | Notes |
|---|---|---|---|
| **636J (OEM size, 45 Ah, small negative terminal)** | ~R1,350–R1,400 | 2024 | Standard fitment. Stock clamps are two-piece, so a 636 with a large terminal can be fitted by swapping only the clamp (~R50). |
| **616** | ~R1,250 (Willard) to R1,400 (Exide) | 2024 | Fits with more room in the battery tray. Opinions differ: some say it lacks cranking amps, others run one without issue. |
| **Varta (via battery centres, e.g. Hi-Q, Willard)** | Not stated | 2024–26 | Owners say they last 5–6 years and are the best option. Sold through battery centres more than general stores. |
| **OEM dealer battery** | ~R2,600 (2026) | 2026 | Owners advise buying an aftermarket Varta instead. |
| **Fitted at service** | ~R1,050 (labour included) | 2026 | Reported as the going rate for a Swift-size battery swap at one shop. |

- **Expected life:** owners quote **2–4 years**, with about 3 years normal. Short trips and cold weather shorten it. A 2024 quote for a 4-year-warranty battery was about R1,500.
- **Wrong size:** one car came out of a previous owner's replacement with an undersized battery and several electrical symptoms. Check the tray fit and terminals after any swap.
- **Warning signs:** slow starts, the dash lights flickering at cranking, and electrical faults after a cold night. An automatic may not roll out of park with a flat battery. Jump-start before you drive.
- **Charging voltage:** one owner recorded erratic readings (12.1 V to 14.9 V) while driving, and a rental car stayed at 13.8 V. Check with a multimeter before blaming the battery, since this could point to the alternator or charging circuit.
- **Key fob:** the fob battery is a standard coin cell that many owners replace themselves for about R20. The dash shows "fob battery low" before it fails. Intermittent keyless on one door was reported as a battery issue.

!!! note "Disagreement on battery size"
    Most owners say the 636 is correct and the 616 is a compromise. A few report the 616 running fine, and one says it doesn't hold enough amps. Treat the 616 as unproven for cold starts.

## Sensors and diagnostics

- **Boost gauge:** the factory gauge does not fill at full boost. One owner says it tops out at about **1.6 bar**. Stock boost is about **1 bar**, peaking near 1.1.
- **Oil temperature:** the Swift Sport has no dedicated oil temperature sensor. The ECU estimates it from coolant temperature and engine load. An owner who tested this found the figure appears on the OBD, but readings differ. Some sources disagree with this, so verify it yourself before buying an oil temp gauge.
- **Fuel gauge and range:** an OBD reader gives a fuel percentage. The "range" figure is a pattern-based estimate. The fuel light can appear anywhere from about 40 km to 23 km remaining.
- **ESP / ABS warning:** usually a wheel speed sensor issue. Causes reported include dirt on the sensor ring, a bent sensor cable and corrosion. Read the specific code with SZ Viewer before replacing parts.
- **Boost faults after fuel:** several owners link low or uneven boost to poor or contaminated fuel. Fixes reported include an octane booster or fuel cleaner, a full tank of quality fuel, and checking vacuum lines. Some cars recovered after a long cruise-control drive, which resets the learning.
- **Learning resets:** clearing codes with an OBD reader or disconnecting the battery clears most faults. Boost learning can take several drives to come back, and it returns gradually.
- **Steering angle sensor:** after alignment or a battery change, the steering zero point may need a reset with a scanner. Some owners did this themselves, and others went to a dealer.
- **Race chips** were reported not to work on ZA cars. One owner said the car runs about 1 bar stock.
- **Auto-locking:** Suzuki does not fit auto-locking doors. An OBD-plugged-in module is available but reportedly costs about R2k and blocks other OBD use.

??? info "ECU variants (unverified)"
    One long post claims early K14C ECUs (2018–2019) are unlocked for flashing over OBD, while later units (2020–21 onward) may need bench unlocking. Owners on the ZA cars report the ECU is locked in general. Treat the claim as unconfirmed, and check the ECU sticker date before buying a tune.

??? info "Tyre pressure gauge"
    One owner uses a Topeak Smart Gauge D2 (rated to 17 bar). Others say cheap digital pumps run very hot and are not suited to car use. Sold via [Mellowvelo](https://mellowvelo.co.za/products/topeak-smart-gauge-d2).

## Where to buy

- **Takealot** (online, nationwide): OBD readers, wireless adapters, and Carlinkit or AAWireless units.
- **Geewiz** (online): 636 batteries. Stock sometimes runs out at short notice, so call before ordering.
- **Battery centres** (Willard, Hi-Q, BBL in Kempton Park, Atlas in Durban area): Varta and 616/636 batteries, with the right fit checked on site.
- **Makro**: Pioneer head unit (2026). Online-only items can be delivered only, not collected in store.
- **Rommies Auto Tuning**: see [Directory](directory.md#rommies-auto-tuning). owners also use it for dyno runs with an exhaust AFR sensor.
- For tuning and ECU work, see [Tuning](tuning.md). For battery and reliability context, see [Reliability](reliability.md). For import duties on electronics, see [Importing parts](importing.md).

![Live fuel-level sensor removal diagram from the service manual](img/IMG-20260314-WA0043.jpg){ width="320" loading=lazy }
/// caption
Fuel level sensor removal from the service manual. The fuel gauge reads from this sensor on the fuel pump assembly.
///

---
<small>Based on community discussion from 2021–2026. Prices and availability change, so confirm with the vendor. Software versions and ECU behaviour vary by production date, so check your own car.</small>
