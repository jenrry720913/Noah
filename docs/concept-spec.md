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
| Cold, early hypothermia | Stiff fingers, weak grip | Large handle usable with gloves; low peak force, about 100 N or less **\[GUESS\]** |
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

Noah's water should stay under 500 mg/L of dissolved solids **\[GUESS\]**, which means the membrane must reject at least 98.6% of the salt in typical seawater (about 35,000 mg/L, approximate). A unit that rejects only 95% would give about 1,750 mg/L, which the WHO describes as unpalatable.

The LSA Code says liferaft water must meet international chemical and microbiological standards. The WHO guidelines below are the usual reference.

| Measure | WHO figure | Noah target |
| --- | --- | --- |
| Total dissolved solids | Under about 600 mg/L tastes good; over about 1,000 mg/L is increasingly unpalatable; no health limit | 500 mg/L or less **\[GUESS\]** |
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

Salt collects on the RO membrane, not on the 0.2 µm filter, so the cleaning design centres on the membrane. The membrane holds back about 98.6% of the salt, and that salt stays on its seawater side. The 0.2 µm filter sits after the membrane and only sees fresh water at 500 mg/L or less. Dissolved salt also passes straight through a 0.2 µm filter, so it cannot clog it while wet.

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
