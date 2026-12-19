# Noah emergency seawater purifier: concept spec v0.1

Dec 13, 2026 · @Jian-You

## Purpose and scope

Noah is a small hand-pumped seawater purifier for 1 to 4 survivors, sized to give each person 2 L of fresh water a day and designed to be worked by people who are cold, injured and exhausted after an accident. This version sets targets for users, output, pump effort, size, materials, standards and lifeboat rules.

Items marked **\[GUESS\]** are working assumptions to confirm or change. Everything else is taken from the cited sources at the end.

## Target users and use scenario

The user is a survivor in a small liferaft or boat, alone or with up to 3 others, who has had no training on the device and is in poor physical condition.

| Who | Context | What they need from Noah |
| --- | --- | --- |
| Yacht and small-boat crews of 1 to 4 | Grab bag or small liferaft | Small, light, works for one person alone |
| Survivors in a larger liferaft or lifeboat | One Noah per 4 people, several units per craft **\[GUESS\]** | Same unit, more of them |
| Boat owners and liferaft service stations | Buy, stow and inspect the kit | Long shelf life, low service cost |

- Time adrift before rescue: plan for up to 7 days **\[GUESS\]**.
- Group size: 1 to 4 people per unit.

## Water need and output target

The daily target is 2 L of fresh water per person. At 1 L per hour **\[GUESS\]**, that is 2 hours of pumping per person per day, so 4 people share 8 hours.

The Sphere humanitarian standard puts survival intake (drinking plus food) at 2.5 to 3 L per person per day, so 2 L is 20% below the lower figure. It is well above the LSA Code minimum for a liferaft, where a manual desalinator may replace 1 L per person made within 2 days.

| People | Water per day (2 L each) | Pumping per day at 1 L/h | Pumping per person |
| --- | --- | --- | --- |
| 1 | 2 L | 2 h | 2 h |
| 2 | 4 L | 4 h | 2 h |
| 3 | 6 L | 6 h | 2 h |
| 4 | 8 L | 8 h | 2 h |

Each person pumps about the same time whatever the group size, so a lone survivor is not worse off. The smallest product on the market today, the Katadyn Survivor 06, makes about 0.84 L/h and weighs 1.13 kg, so Noah's targets of more output at less weight are ambitious **\[GUESS\]**.

## Hand pump designed for weakened survivors

Noah is a hand-pumped reverse osmosis (RO) unit with energy recovery, so most of the pumping effort is reused instead of lost with the brine. Every design choice assumes the user is cold, dehydrated, seasick or injured, and may be alone.

Noah is used on the soft, moving floor of a liferaft, so nothing in the design pushes against the ground. The lever pivots on the unit’s own body and pulls toward a fixed body handle, so the pumping force is held entirely in the user’s hands, arms or lap. Three holds are supported:

1. **Two hands:** one hand on the body handle, one on the lever grip.
2. **Lap-held:** the unit is strapped to the thigh with a quick-release strap, and both hands work the lever.
3. **Shared:** one person holds the unit steady while another pumps, so tired survivors can take turns **\[GUESS\]**.

| Survivor condition | Effect on pumping | Design response |
| --- | --- | --- |
| Cold, early hypothermia | Stiff fingers, weak grip | Large handle usable with gloves; low peak force, 40 N or less at the grip (see Feasibility) **\[GUESS\]** |
| Dehydration and seasickness | Low stamina, nausea | Short sessions pay off: 10 minutes gives about 170 mL at 1 L/h; no long pressure build-up before water flows **\[GUESS\]** |
| Injured arm or hand | One usable limb | Body handle in one hand, lever in the other; or clamp the unit on the lap with the thigh strap and pump with the good arm |
| Shock, fatigue, confusion | Mistakes in setup | 3 steps or fewer from bag to water; parts cannot be fitted wrong; picture card **\[GUESS\]** |
| Cramped, moving raft | No stable surface | Never braced on the floor: a raft floor is soft and moves. Pumping forces close inside the unit, between lever and body handle, so it works held in the hands or on the lap, sitting or lying; tethered to the raft |
| Darkness | Cannot see controls | Glow-in-the-dark marks on handle, intake and outlet **\[GUESS\]** |

Pump effort targets to test with real users:

- A weakened adult can pump for 10 to 15 minutes, rest, and repeat, without losing the water already made **\[GUESS\]**.
- Stroke rate of about 30 to 40 per minute; the IMPA-listed lifeboat unit uses 40 **\[GUESS\]**.
- Effort tested on people with reduced grip strength, not only fit adults **\[GUESS\]**.
- Intake hose with a floating pre-filter; fresh water runs through a short outlet tube straight into a drinking bottle, which screws or clips onto the outlet so no water is spilled in a moving raft \[GUESS\].
- Other methods (solar still, chemical kit, electric RO) are out of scope for this version.

## Size, weight and packaging

Noah must stay small: it should weigh 1 kg or less and pack to about 1 L in volume **\[GUESS\]**, small enough for a grab bag or a small liferaft's equipment pack. The LSA Code asks that lifeboat equipment be "as small and light as possible" and packed compactly.

| Item | Target | Basis |
| --- | --- | --- |
| Weight, ready to use | 1 kg or less | **\[GUESS\]**; Survivor 06 is 1.13 kg |
| Packed size | About 20 x 8 x 6 cm | **\[GUESS\]** |
| Storage temperature | -30 to +65 °C without damage | LSA Code 1.2.2 |
| Working in seawater | -1 to +30 °C | LSA Code 1.2.2 |
| Packaging | Sealed, watertight, with a lanyard to tie it to the raft | **\[GUESS\]** |
| Shelf life | 5 years between services | **\[GUESS\]**; needs a membrane preservative |
| Instructions | Picture card on the unit, no reading needed | **\[GUESS\]** |

Survivors collect the water in a bottle. The kit includes one 1 L bottle marked every 100 mL, with a neck that fits the outlet; a standard PET bottle neck also fits, so any bottle on board can be used **\[GUESS\]**.

## Materials

Every wetted part must survive seawater for years without corroding, rotting or growing fungus, which the LSA Code requires of all life-saving equipment. Parts that touch the drinking water must be food-contact grade.

| Part | Proposed material | Why |
| --- | --- | --- |
| Membrane | Seawater-grade thin-film composite RO membrane **\[GUESS\]** | Needs high salt rejection; see the standards section |
| 0.2 µm bacteria filter (standard) | Hollow-fibre or membrane cartridge on the fresh-water outlet, after the RO membrane **\[GUESS\]** | Second barrier so no bacteria reach the cup if the RO membrane or a seal leaks |
| Pressure housing and piston | Glass-filled engineering plastic or 316 stainless steel **\[GUESS\]** | Corrosion-resistant and stiff at high pressure |
| Seals | Seawater-resistant elastomer, e.g. EPDM or nitrile **\[GUESS\]** | Must stay soft after years of storage at -30 to +65 °C |
| Lever and frame | Reinforced plastic, high-visibility orange | LSA asks for reddish-orange or highly visible colour |
| Hoses and pre-filter | Food-contact PVC or silicone, coarse mesh pre-filter on the intake **\[GUESS\]** | Keeps sand and plankton off the membrane |
| Fasteners | 316 stainless or titanium **\[GUESS\]** | No rust in salt air |

## Safety and drinking water standards

Noah's water should stay under 600 mg/L of dissolved solids typically and 1,000 mg/L at worst (revised in Feasibility) **\[GUESS\]**, which means the membrane must reject about 98.4% or more of the salt in typical seawater (about 35,000 mg/L, approximate). A unit that rejects only 95% would give about 1,750 mg/L, which the WHO describes as unpalatable.

The LSA Code says liferaft water must meet international chemical and microbiological standards. The WHO guidelines below are the usual reference.

| Measure | WHO figure | Noah target |
| --- | --- | --- |
| Total dissolved solids | Under about 600 mg/L tastes good; over about 1,000 mg/L is increasingly unpalatable; no health limit | 600 mg/L typical, 1,000 mg/L worst case **\[GUESS\]** |
| Chloride | Taste threshold about 200 to 300 mg/L | Under 250 mg/L **\[GUESS\]** |
| Sodium | Taste threshold about 200 mg/L | Under 200 mg/L **\[GUESS\]** |
| Boron | Health guideline 2.4 mg/L; can be hard to meet in desalinated water | 2.4 mg/L or less |
| Bacteria and viruses | Should be absent | Membrane intact; test to be defined |

Safety features to design in:

- A 0.2 µm sterilising-grade filter on the fresh-water outlet as a second barrier against bacteria. This is the standard Noah is built to. It adds little pumping effort because it sits on the low-pressure side **\[GUESS\]**. It does not stop viruses, so the RO membrane stays the main barrier for those.
- A built-in salt indicator that warns if the membrane leaks **\[GUESS\]**.
- Flush the first output after unpacking, because storage preservative must not be drunk.
- Clear warning on the unit: never drink seawater or mix it with fresh water.
- No sharp edges or pinch points, since it is pumped for hours by tired hands.

## Salt build-up and cleaning

Salt collects on the RO membrane, not on the 0.2 µm filter, so the cleaning design centres on the membrane. The membrane holds back about 98.6% of the salt, and that salt stays on its seawater side. The 0.2 µm filter sits after the membrane and only sees fresh water at about 600 mg/L or less. Dissolved salt also passes straight through a 0.2 µm filter, so it cannot clog it while wet.

Salt blocks the unit in three ways:

| Where | How it blocks | Design response |
| --- | --- | --- |
| Membrane surface during pumping | Salty layer builds up where water leaves the seawater stream; at high recovery, calcium salts (scale) can form | Crossflow: the brine stream sweeps the membrane on every stroke. Fixed low recovery of about 10% **\[GUESS\]**, set by the energy recovery ratio. At 10%, brine is about 39 g/L, about a tenth of the point where table salt crystallises (about 360 g/L) |
| Inside the unit after use | Seawater left inside dries out and leaves salt crystals that jam valves and can tear the membrane | Flush after each session: a flush valve sends 100 to 200 mL of the unit's own fresh water back through the membrane **\[GUESS\]**. Then cap the hoses so the membrane stays wet |
| Pre-filter on the intake | Plankton, sand and oil build up on the mesh | Floating pre-filter that rinses by shaking in the sea; one spare mesh in the kit **\[GUESS\]** |

How the user knows it is time to clean:

- A pop-up pressure pin on the pump shows red when the pressure gets too high, which means the membrane is fouling **\[GUESS\]**.
- Lever force rising for the same output is the same warning, written on the picture card.
- If a flush does not bring the pin back to green, the salt indicator and output rate tell the user whether the unit still makes safe water.

The 0.2 µm filter is drained and capped with the rest of the unit after each session, so no water dries inside it.

## Feasibility: pressure and salt removal

Both make-or-break problems can be solved by hand, but only with an energy-recovery piston and a longer lever than the P0 drawing shows. The fresh water will also be nearer 600 mg/L of salt than the 500 mg/L first targeted. Katadyn’s hand units show the physics works at this size: the Survivor 06 makes 0.89 L/h at 55 bar and 40 strokes per minute, weighs 1.13 kg, and rejects 98.4% of salt on average (96% minimum).

### Pressure: can a weak hand reach 55 bar?

Seawater must be pushed through the RO membrane above its osmotic pressure, about 27 bar (approximate); hand units run at about 55 bar. The 0.2 µm filter needs under 1 bar, so it is not the problem; the membrane is.

The trick is that the hand only has to pressurise the fresh water it makes, not all the seawater. With an energy-recovery (differential) piston, the high-pressure brine pushes on the back of the piston and returns most of the work. Without it, the force is about 10 times higher at 10% recovery.

| Case at 1 L/h, 40 strokes/min | Fresh water per stroke | Force at piston | Hand force at 1.3:1 lever (P0 drawing) | Hand force at 6:1 lever (P1 proposal) |
| --- | --- | --- | --- | --- |
| No energy recovery, 10% recovery | 4.2 mL seawater pressurised | about 900 N, plus seal friction | about 970 N: impossible | about 210 N: too hard |
| Energy-recovery piston, 25 mm stroke | 0.42 mL | about 90 N, about 130 N with friction **\[GUESS\]** | about 100 N: hard for a weak survivor | about 22 N |
| Energy-recovery piston, 15 mm stroke | 0.42 mL | about 150 N, about 215 N with friction **\[GUESS\]** | about 165 N | about 35 N, 90 mm hand travel |

Force at the piston = 55 bar × the piston’s differential area, sized so each stroke makes 0.42 mL. Hand force = piston force ÷ lever ratio. Friction of +40% is an assumption to test.

**Verdict:** the current target of about 100 N is only met with the P0 lever if the seals are very good, and it is too hard for an injured, cold survivor. Changes for P1:

- Move the lever pivot close to the piston for about a 6:1 ratio, giving 25 to 35 N at the grip with 60 to 90 mm of hand travel **\[GUESS\]**.
- New target: peak hand force 40 N or less at the grip **\[GUESS\]**.
- Energy-recovery piston is a must, not an option.

### Energy: how much work per litre?

The ideal work is 55 bar × 1 L = 5.5 kJ per litre of fresh water. With pump and seal losses of 50 to 75% **\[GUESS\]**, the hand puts in about 11 to 22 kJ per litre. At 1 L/h that is 3 to 6 W, well under the 20 to 40 W a weakened adult can keep up in short bouts (estimate to verify). Energy is not the limit; peak force and fatigue in the hand are.

| Target | Pumping time | Average power |
| --- | --- | --- |
| 2 L per person, 1 L/h | 2 h per person per day | 3 to 6 W |
| 8 L for 4 people in 8 h | 8 h shared | 3 to 6 W |

### Salt removal: will the water be drinkable?

Fresh-water salt = seawater salt × (1 − rejection). With 35,000 mg/L seawater (approximate) and 10% recovery, the membrane sees about 37,000 mg/L on average.

| Membrane rejection | Fresh water salt | WHO taste guide |
| --- | --- | --- |
| 98.6% (P0 target) | about 520 mg/L | Good (under about 600) |
| 98.4% (Survivor average) | about 590 mg/L | Good, just |
| 96% (Survivor minimum) | about 1,480 mg/L | Unpalatable (over about 1,000), but no WHO health limit |

**Verdict:** 500 mg/L is not reliable with today’s small membranes. Change the target to 600 mg/L or less typical and 1,000 mg/L or less worst case, and require a membrane rated at least 98.5% at 55 bar **\[GUESS\]**. Cold water lowers output, so output must be tested at 10 °C too.

Salt build-up on the membrane is handled by crossflow at about 10% recovery and a fresh-water flush after each use (see Salt build-up and cleaning above). The membrane area needed is about 0.07 m² at a typical seawater flux of 12 to 15 L/m² per hour (approximate), which a small spiral-wound element can hold; to confirm with a membrane supplier.

### What this changes

| Item | Was | Now |
| --- | --- | --- |
| Peak hand force | About 100 N | 40 N or less at the grip **\[GUESS\]** |
| Lever ratio | About 1.3:1 (P0) | About 6:1, pivot near the piston |
| Energy recovery | Assumed | Required |
| Fresh water salt | 500 mg/L or less | 600 mg/L typical, 1,000 mg/L worst case |
| Membrane | Seawater RO | Rated at least 98.5% rejection at 55 bar, about 0.07 m² |

Next proof step: a bench test of one membrane and a differential piston at 55 bar, measuring force, output and salt at 10 and 25 °C **\[GUESS\]**.

## P1 pump: batch pump-and-lock cycle

The P1 pump works in batches: the survivor pumps up a charge, locks it, rests while about 60 mL of fresh water flows into the bottle, then dumps the salty brine by hand and starts again. This works and may use less energy than the continuous P0 pump, but it needs a spring to hold the pressure, and it makes about 0.5 L/h instead of 1 L/h **\[GUESS\]**.

### Why a spring is needed

Water barely compresses, so a pump that is only locked loses its pressure after about 0.25 mL of water leaves a 200 mL chamber. Waiting would not help. P1 therefore pumps into a **spring-loaded pressure chamber**: the spring keeps pushing on the seawater while fresh water leaves, so pressure only falls slowly, from about 65 to about 45 bar over one batch **\[GUESS\]**.

### The cycle

1. **Fill:** open the intake; about 300 mL of seawater enters the pressure chamber **\[GUESS\]**.
2. **Pump and lock:** close the intake and pump the lever until the gauge reaches the green band (about 65 bar). A check valve locks the pressure in; the lever can be let go.
3. **Wait and collect:** the spring pushes seawater through the membrane. Fresh water passes the salt indicator and the 0.2 µm filter into the bottle. The gauge needle falls as the batch gets saltier.
4. **Lock and dump:** when the needle reaches the red line (about 45 bar), flip the spring lock so the spring stops pushing, then open the brine dump valve. About 240 mL of concentrated brine drains to the sea and sweeps salt off the membrane.
5. **Repeat:** close the dump valve, release the spring lock, and refill.

### New and changed parts

| Part | Job |
| --- | --- |
| Spring-loaded pressure chamber (gas accumulator preferred; disc springs too heavy) | Stores the pumping energy and keeps the membrane pressurised while the user rests |
| Spring lock (latch lever) | Holds the spring back so the brine can be dumped without wasting stored energy |
| Brine dump valve (quarter-turn, orange) | Drains the salty batch to the sea by hand |
| Pressure gauge, 0 to 100 bar, green band 45 to 65 bar | Shows when to stop pumping and when to dump |
| Check valve on the pump outlet | Locks the pressure in after pumping |
| Energy-recovery piston | No longer needed, which makes the pump simpler |

### Numbers per batch

| Item | Value **\[GUESS\]** |
| --- | --- |
| Fresh water per batch | 60 mL (20% of the 300 mL charge) |
| Brine dumped per batch | 240 mL, so about 4 L of seawater per 1 L of fresh water (P0: 10 L) |
| Energy stored in the spring | about 330 J (60 mL at 55 bar average) |
| Pumping to charge | about 100 strokes, about 2.5 min at 40 per minute |
| Peak hand force at 65 bar | about 45 N with a 6:1 lever and a 0.3 cm² pump piston, including about 40% friction |
| Flow time (resting) | about 4 min |
| Dump and refill | about 1 min |
| Whole cycle | about 7.5 min, so about 0.5 L/h |
| Energy per litre | about 6 to 8 kJ, against 11 to 22 kJ for P0 |

### Trade-offs

- **Output falls to about 0.5 L/h.** 2 L per person takes about 4 hours of cycles a day, of which about 1.3 hours is pumping. One unit cannot give 4 people 8 L in 8 hours; it covers 2 people. Options: one unit per 2 people, or a bigger membrane and spring.
- **The spring adds weight.** A disc-spring stack storing 330 J would weigh about 2 kg (see Material cost). A gas accumulator of about 0.22 L is lighter but can lose pressure over 5 years in storage, so the unit likely ends up at about 1.5 to 2 kg, over the 1 kg target.
- **Pressure must hold for about 5 minutes.** A leak of even 1 mL per minute at the valves or seals would cost about a quarter of each batch.
- **Peak hand force does not drop.** The last strokes still have to reach about 65 bar. The gain is rest between charges, not a lighter stroke.
- **Salt is handled better.** Every batch ends with a dump and a rinse, so salt cannot build up on the membrane between flushes.

**Decision needed:** keep the batch design and accept about 0.5 L/h and about 1.5 to 2 kg, or keep the continuous P0 pump for groups of 3 to 4.

## Material cost: P0 continuous vs P1 batch

A one-off prototype of either model costs about US$1,400 to 1,600 in parts. At volume (about 10,000 units) the parts cost about $70 for P0 and $100 for P1, plus tooling and assembly. For comparison, the Katadyn Survivor 06 sells for [$1,700](https://defender.com/en_us/katadyn-survivor-06-ls-1-res-compact-emergency-desalinator-8021278) and its replacement membrane kit for [$490](https://reach.dog/shop/noreast-marine-systems/products/membrane-replacement-kit-for-survivor-06-ls). Prices are in US$ as of 2026-12-17. A figure with a link is a supplier price; every other figure is an estimate **\[GUESS\]**.

| Part | P0 prototype | P0 volume | P1 prototype | P1 volume | Basis |
| --- | --- | --- | --- | --- | --- |
| RO membrane, about 0.07 m² | $130–160 | $10–15 | $130–160 | $10–15 | 305 × 305 mm FilmTec flat sheet: [$127](https://www.sterlitech.com/reverse-osmosis-ro-membrane) to [$158](https://zoro.com/sterlitech-dow-filmtec-flat-sheet-membrane-xle-pa-tfc-ro-305-x-305mm-1pk-ymxle3001/i/G1867401) (brackish grade; seawater grade to quote) |
| Membrane housing, 70 bar | $80 | $6 | $80 | $6 | Estimate |
| Pump piston, cylinder, seals | $300 (energy-recovery piston) | $15 | $100 (simple piston) | $6 | Estimate |
| Check valves, 100 bar or more | $160 (2) | $4 | $160 (2) | $4 | Estimate; a 500 psi steel check valve is [$42.69](https://www.zoro.com/zoro-select-14-fnpt-x-mnpt-stainless-steel-piston-spring-check-valve-chk-sst-410-4f4m-b/i/G3456966/) but too weak; 3,000 psi types are [listed](https://www.mcmaster.com/product/1874N1/) |
| Pressure store | none | none | $150–300 | $25–40 | See below |
| Spring lock | none | none | $40 | $2 | Estimate |
| Flush or brine dump valve | $60 | $3 | $70 | $4 | Estimate |
| Pressure pin (P0) or gauge 0–100 bar (P1) | $20 | $2 | about $86 | $6 | WIKA 40 mm 100 bar gauge [£67.56](https://uk.rs-online.com/web/p/pressure-gauges/2228107) (about $86) |
| 0.2 µm bacteria filter | $20 | $5 | $20 | $5 | Estimate for a small capsule; a large lab capsule is [$266](https://www.sterlitech.com/polypropylene-capsule-filter-cpp0259rr) |
| Salt indicator | $15 | $2 | $15 | $2 | Estimate |
| Body (CNC prototype, moulded at volume) | $500 | $10 | $500 | $10 | Estimate; moulds about $50,000–150,000 extra |
| Lever, body handle, thigh strap | $60 | $5 | $60 | $5 | Estimate |
| Hoses, pre-filter float, fittings | $50 | $5 | $50 | $5 | Estimate |
| 1 L marked bottle | $8 | $1.50 | $8 | $1.50 | Estimate |
| **Total parts** | **about $1,400** | **about $70** | **about $1,500–1,650** | **about $95–110** |  |

**The P1 pressure store is heavier than first thought.** A disc spring of 25 mm stores only about 0.6 J (estimate), so 330 J needs about 550 discs. That would cost about $300 at [$0.54 each](https://www.zoro.com/disc-springs-aheavy-25x122x15mm-pk25-m363002620015/i/G2647289/) and weigh about 2 kg. A gas (diaphragm) accumulator is the better choice: it needs about 0.22 L of gas to deliver 60 mL between 65 and 45 bar. Off-the-shelf steel accumulators weigh 0.7 kg for only [0.075 L](https://shop.hansa-flex.de/en_GB/hydraulic-components/pressure-accumulators/diaphragm-accumulator/hk-olm-0-075-250-a/p/HKOLM0-075250A), because they are rated to 250 bar, so a custom 70 bar composite accumulator is needed to save weight.

**Verdict:** the parts cost almost the same for both prototypes. At volume, P1 costs about $30 more, mostly for the pressure store and gauge. P0’s expensive part is the energy-recovery piston; P1’s is the pressure store. Neither cost includes assembly, pressure testing, certification or packaging.

## P2: pushed to the limit

P2 is the best Noah that current materials allow. It has a titanium and ceramic pressure core, a high-rejection seawater membrane, no steel, brass or aluminium in contact with water, and spares and a second barrier for every part whose failure would stop water. It targets 0.8 kg and about 180 × 70 × 55 mm **\[GUESS\]**, against the Survivor 06’s 1.13 kg at 0.89 L/h. The parts cost rises to about $3,000 to 5,000 for a prototype and $120 to 180 at volume **\[GUESS\]**.

P2 uses the continuous energy-recovery pump (P0 layout), because it is the smallest and lightest and has the fewest valves. The batch option (P1) would add about 0.5 to 1 kg for its pressure store, plus a gauge and two more valves that can fail. If you choose P1, the same materials and failure review below still apply.

### Materials

| Part | P2 material | Why |
| --- | --- | --- |
| Pump cylinder, membrane end caps, high-pressure passages | Titanium Grade 5, machined from solid | Does not corrode in seawater and weighs about 45% less than steel for the same size while matching the strength of many steels. Parker’s Village Marine watermaker pumps use a [solid titanium manifold](https://ph.parker.com/us/en/parker-village-marine-titan-high-pressure-water-pump-series1) for this reason |
| Piston (plunger) | Zirconia ceramic | Hard, smooth and corrosion-proof, so seals last longer. The same pumps use [ceramic plungers](https://ph.parker.com/us/en/parker-village-marine-titan-high-pressure-water-pump-series1) |
| Dynamic seals | Filled PTFE or UHMW-PE lip seals with EPDM energisers **\[GUESS\]** | Low friction, which lowers hand force; no swelling in seawater |
| Check valves | Zirconia balls on titanium seats | Will not corrode or stick with salt crystals the way steel balls can **\[GUESS\]** |
| Membrane | High-rejection seawater polyamide, SW30XHR class, in a small factory-sealed spiral element | The full-size element is rated at [99.82% salt rejection and 93% boron rejection](https://epiint.evoqua.com/siteassets/documents/Imported-Assets/W2T822684/XHR440) at 55 bar |
| Outer shell and body handle | Glass-fibre reinforced PA12, high-visibility orange | Impact-resistant at −30 °C, does not soak up water, cheap to mould **\[GUESS\]** |
| Lever | Carbon-fibre reinforced PA, titanium pivot pin | Stiff and light, with no metal to corrode |
| Fasteners | Titanium | No rust and no galvanic corrosion against the titanium core |
| 0.2 µm filter | Hollow-fibre PES cartridge, click-in | Large surface area in a small size, so slow to clog **\[GUESS\]** |

### Expected water quality

The full-size SW30XHR element would give about 70 mg/L at 99.82%. A small hand-built element leaks more round its seals, so P2 plans for 99.0 to 99.5% **\[GUESS\]**. That gives about 190 to 370 mg/L, well inside the 600 mg/L target. At 93% boron rejection and about 4.5 mg/L of boron in seawater (approximate), boron stays near 0.3 mg/L, far under the WHO limit of 2.4 mg/L.

### Strength targets **\[GUESS\]**

- Pressure parts burst at 4 times the working pressure or more: at least 280 bar against 70 bar.
- Relief valve opens at 80 bar so a jammed outlet cannot burst the unit.
- Survives a 1.5 m drop onto a hard deck, packed and unpacked.
- Sealed shell, watertight when submerged at 1 m.
- Lever takes a 1,000 N abuse load without breaking.
- Stores from −30 to +65 °C (LSA Code 1.2.2) and works in seawater from −1 to +30 °C.

### Failure-mode review

Every failure that would stop safe water has either a second barrier or a spare in the kit. The kit carries a spare membrane cartridge, a spare 0.2 µm cartridge, a spare seal kit and a spare pre-filter, adding about 150 g **\[GUESS\]**.

| Failure | What the survivor sees | Prevention | Backup or redundancy |
| --- | --- | --- | --- |
| Membrane tear or seal bypass | Salty water | High-rejection membrane, factory-sealed element | Salt indicator warns; spare membrane cartridge, swapped by hand without tools |
| Membrane fouled or scaled | Output falls, lever gets harder | Crossflow at about 10% recovery, pre-filter | Flush valve and pressure pin; spare membrane |
| Membrane dried or frozen in storage | No output or salty water on first use | Sealed wet storage with preservative | Spare membrane, stored separately |
| Piston seal leak | Pressure never builds | Ceramic plunger, low-friction seals | Spare seal kit, replaceable by hand |
| Check valve stuck by sand or salt | No output | Ceramic balls, pre-filter, flush after use | Two outlet check valves in series, so one stuck open does not lose pressure |
| Over-pressure (blocked outlet or frozen filter) | Burst risk | Burst strength 4 times working pressure | Relief valve at 80 bar |
| Lever or pivot breaks | Cannot pump | Composite lever, titanium pin, 1,000 N abuse load | Spare pin in the kit **\[GUESS\]** |
| 0.2 µm filter clogged | Slow or no flow | Only fresh water reaches it; drained after use | Spare cartridge. There is no bypass, so unfiltered water can never reach the bottle |
| Intake hose kinked or lost | No feed | Kink-resistant spiral hose, tethered | Spare pre-filter; hose clips back on |
| Corrosion | Parts seize or leak | No steel, brass or aluminium in the water path | None needed |
| User mistake (drinks preservative, mixes seawater) | Illness | Picture card, colour-coded and keyed fittings | First-flush cup marked “do not drink” **\[GUESS\]** |

### Cost of P2

| Part | Prototype | Volume (about 10,000) |
| --- | --- | --- |
| Titanium cylinder, end caps, passages (5-axis machined) | $1,500–3,000 | $40–80 |
| Zirconia plunger and ceramic check valves (3), relief valve | $300–500 | $10–20 |
| High-rejection membrane element, custom small spiral, plus spare | $300–600 | $25–40 |
| Seals, spare seal kit | $80 | $5 |
| Composite shell, handle and lever (printed prototype, moulded at volume) | $400 | $12 |
| 0.2 µm hollow-fibre cartridge, plus spare | $40 | $8 |
| Salt indicator, pressure pin, flush valve | $100 | $8 |
| Hoses, pre-filter, strap, bottle, spares pouch | $80 | $10 |
| **Total parts** | **about $3,000–5,000** | **about $120–180** |

All P2 costs are estimates **\[GUESS\]**. The titanium core is the biggest rise: P2 parts at volume cost about 2 to 2.5 times P0’s $70. The Survivor 06 sells for [$1,700](https://defender.com/en_us/katadyn-survivor-06-ls-1-res-compact-emergency-desalinator-8021278), which leaves room for P2’s price.

### Must be bench-tested before P2 is trusted

1. Burst test of the titanium core to 280 bar or more, and a 1,000-cycle pressure fatigue test.
2. Seal life: 50,000 strokes at 55 to 70 bar with seawater and sand, measuring leakage and hand force.
3. Salt and boron rejection of the small element at 10 and 25 °C, new and after 30 days of use.
4. Hand force and fatigue with cold, gloved and one-handed volunteers, target 40 N or less at the grip.
5. Storage: membrane and seals aged to simulate 5 years, then cycled from −30 to +65 °C, then run.
6. Drop from 1.5 m, 1 m submersion, and 1,000 N abuse load on the lever.
7. Fouling: run on real coastal seawater with plankton and oil until output halves, then flush and measure recovery.
8. Bacteria challenge of the 0.2 µm filter, and a check that no path lets water bypass it.

## SOLAS and LSA Code rules

Under SOLAS Chapter III, the IMO's LSA Code lets a manually powered reverse osmosis desalinator replace part of the stored water, as long as it makes that amount within 2 days. To be sold for ships, Noah needs type approval from a flag state, such as the US Coast Guard approval the Katadyn Survivor 06 holds.

| Rule | Lifeboat (LSA 4.4.8.9) | Liferaft (LSA 4.1.5.1.19) |
| --- | --- | --- |
| Stored fresh water | 3 L per person | 1.5 L per person |
| May be replaced by any desalting apparatus | 1 L per person, made within 2 days | 0.5 L per person, made within 2 days |
| May be replaced by a manual RO desalinator | 2 L per person, made within 2 days | 1 L per person, made within 2 days |

General LSA Code 1.2.2 rules that apply to Noah:

- Not damaged in stowage from -30 to +65 °C; works in seawater from -1 to +30 °C.
- Resists rot, corrosion, seawater, oil, fungus and sunlight.
- Reddish-orange or another highly visible colour.
- Marked with its approval details.

The lifeboat text also refers to a separate description of the desalinator in LSA 4.4.7.5, which this draft has not yet read. The ISO 18813 standard on survival craft equipment is also worth checking.

## Open questions

- [ ] Which matters more if both cannot be met: 1 L/h output, or 1 kg weight?
- [ ] Should Noah aim for SOLAS type approval, or sell first to yachts and small boats?
- [ ] How many days of use should it be designed for: 7 days, or longer?
- [ ] Is there a target price?

## Sources

- [IMO LSA Code, 2017 edition](https://law.resource.org/pub/us/cfr/ibr/inc/imo/imo.lsa.2017.pdf): 1.2.2, 4.1.5.1.19, 4.4.8 and 4.4.8.9
- [DCP circular on lifeboat drinking water](https://www.preventionatsea.com/assets/public/files/DCP%20-%20Circular%2003-01-14%20-%20Lifeboat%20Equipments%20Drinking%20Water.pdf)
- [Sphere water supply standard 1](https://sphereprototype.conted.ox.ac.uk/standards/watersupply/accessAndWaterQuantity.html): survival water intake
- [WHO drinking water guidelines, acceptability aspects](https://cdn.who.int/media/docs/default-source/wash-documents/water-safety-and-quality/dwq-guidelines-4/gdwq_4ed_with_third-addenda_acceptability-aspects.pdf): TDS, chloride, sodium
- [WHO boron fact sheet](https://www.who.int/docs/default-source/wash-documents/wash-chemicals/boron-chemical-fact-sheet.pdf)
- [Katadyn Survivor 06 product page](https://www.katadyngroup.com/ch/en/8013419~p6786)
- [IMPA catalogue: manual lifeboat RO desalinator](https://impa-catalogue.shipserv.com/33-safety-equipment/lifeboat-liferaft-accessories/reverse-osmosis-desalinator/desalinator-reverse-osmosis-manually-powered-for-lifeboat)
- [Katadyn Survivor 06 technical data sheet](https://toplicht.imgbolt.de/media/1b/22/1d/1731626228/3441-006-TDS-EN.pdf): 0.89 L/h, 55 bar, 40 strokes/min, 98.4% average rejection
- [Katadyn Survivor 35 technical data sheet](https://toplicht.imgbolt.de/media/f1/f4/89/1731626230/3441-035-TDS-EN.pdf): 4.5 L/h, 30 strokes/min
