# Lifeboat desalination methods compared

Dec 13, 2026 · @Jian-You

## Summary

The first design is a small hand-pumped reverse osmosis (RO) desalinator for 1 to 4 people, making 2 L per person per day, up to 8 L a day. It must be workable by survivors who are injured, cold, seasick or exhausted, so low force per stroke and short shifts matter more than speed. SOLAS rules already let a hand-pumped RO unit replace up to 2 of the 3 litres of stored water per person. Passive methods (forward osmosis bags, solar stills) stay as optional backups; chemical kits are ruled out.

Figures marked *(guess)* are my estimates, not from a source.

## Water needs and design assumptions

The design target is 2 L per person per day for 1 to 4 people. That is above the \~1.2 L a resting adult loses in ideal conditions, leaving margin for heat and sweating ([Crisis Medicine](https://www.crisis-medicine.com/how-long-can-a-human-survive-adrift-at-sea/)).

| Item | Value | Basis |
| --- | --- | --- |
| Minimum survival water | \~1.2 L/person/day | [Crisis Medicine](https://www.crisis-medicine.com/how-long-can-a-human-survive-adrift-at-sea/) |
| SOLAS lifeboat stored water | 3 L/person total | [LSA Code summary](https://merchantmarinehub.blogspot.com/2025/09/lifeboat-vs-life-raft-provisions-solas.html) |
| Water a manual RO unit may replace | up to 2 L/person, if it makes that in 2 days | [LSA Code summary](https://merchantmarinehub.blogspot.com/2025/09/lifeboat-vs-life-raft-provisions-solas.html) |
| Design crew size | 1 to 4 people | Jian-You |
| Design water target | 2 L/person/day | Jian-You |
| Design daily output | 2 L/day (1 person) to 8 L/day (4 people) | 4 × 2 L |
| Design pump rate | *\~1 L/h, all daily water made within 8 h* | Jian-You: 8 L for 4 people in 8 h, about 2 h each |
| Sustainable effort of a weakened survivor | \~20–40 W in 10–15 min bouts *(guess)* | to verify against ergonomics data |

The SOLAS figures come from a secondary summary and should be checked against the official LSA Code.

The SOLAS figures come from a secondary summary and should be checked against the official LSA Code before any certification work.

## Comparison of methods

Only manual RO meets the 8 L/day design target for 4 people with one unit; every passive method makes under 2 L/day per unit.

| Method (example) | Output | Power or effort | Weight / packed size | Cost (USD) | Shelf life | Reliability at sea |
| --- | --- | --- | --- | --- | --- | --- |
| Manual RO, small ([Katadyn Survivor 06](https://katadyn.com/fr/products/8013419-katadyn-survivor-06)) | \~0.5 L/h, \~6 L/day per maker; some sellers say 0.9 L/h | Continuous hand pumping, tiring; 1 person at a time | 1.13 kg, handheld | \~$575 in 2007 ([Practical Sailor](https://www.practical-sailor.com/?p=2464)); \~$1,000–1,500 now *(guess)* | Years if membrane is stored with biocide *(guess)* | Proven, USCG approved; membrane can foul or be damaged by pumping too hard |
| Manual RO, large ([Katadyn Survivor 35](https://defender.com/en_us/katadyn-survivor-35-watermaker-8019948)) | up to 4.5 L/h, 98.4% salt rejection | Hard pumping, best shared by a group of 10+ | 3.2 kg, 56 × 14 × 9 cm | $3,480 | Years if stored properly *(guess)* | Proven; heavier, needs mounting point |
| Forward osmosis drink bag ([SeaPack](https://www.practical-sailor.com/?p=2464)) | \~0.5 L per sugar charge in 4–9 h; 0.59 L in 6 h in test | None; passive | IV-bag size, light | $120 for 5 charges ($24 per 0.5 L) | 3 years; filter usable 10 days once wet | Simple, no moving parts; output is a sugary drink and very low volume |
| Inflatable solar still ([Aquamate](https://www.force4.co.uk/item/Aquamate/Solar-Still/DXG)) | 0.5–2 L/day | None; needs sun and calm-ish water | 1.35 kg, 36 × 22 × 6 cm | \~£165 / \~$355–400 | Several years *(guess)* | Low in cloud, night, rough seas; spray can contaminate output |
| Chemical desalting kit ([WWII silver zeolite](https://patents.google.com/patent/US2600719)) | \~0.45 L per 68 g briquette per test | Mixing and filtering, \~20 min per batch | \~150 g of chemical per litre *(guess)* | Not sold today | Unknown | Obsolete; heavy per litre, silver and barium residues |
| Battery or solar RO (e.g. Katadyn PowerSurvivor 40E) | \~5–6 L/h *(approximate, from memory)* | 12 V supply, \~4 A *(approximate)* | \~5 kg *(approximate)* | $2,000+ *(guess)* | Years | Depends on battery; most lifeboats lack spare power |

Rain catching is free and should be part of any kit, but it cannot be planned on.

## Method notes

**Manual reverse osmosis.** A hand pump pushes seawater through a membrane at high pressure (around 55–65 bar *(approximate)*), leaving salt behind. It is the only proven method that scales to a group. Its weaknesses are fatigue, cost, and membrane care: a dry or frozen membrane can crack, and stored units need a preservative.

**Forward osmosis drink bag.** A sugar or salt concentrate inside a membrane bag pulls fresh water out of seawater with no effort. The Practical Sailor test made 0.59 L in 6 hours at 15–18 °C. Each charge is single use, so output is limited by how many charges are packed.

**Solar still.** Sun heats seawater, vapour condenses on a clear dome, and drips into a pouch. It needs no work but makes only 0.5–2 L/day, and almost nothing at night or under cloud. Waves can spill salt water into the collected water.

**Chemical desalting.** Silver zeolite briquettes swap sodium and chloride for silver and precipitate them. WWII kits worked but each briquette treated less than half a litre, so they are far too heavy per litre for modern use.

**Others worth noting.** Battery RO units need power a lifeboat seldom has. Rain catchment and sponges for dew are low-cost add-ons, not primary sources.

## Recommendation for the first design

Build a compact hand-pumped RO unit for 1 to 4 people at about 1 L/h, so a full day's water (up to 8 L for 4 people) is made within 8 hours of pumping. It sits between the Survivor 06 (\~0.5 L/h, 1.13 kg), which would need 16 h, and the Survivor 35 (4.5 L/h, 3.2 kg). Four people share the 8 h as about 2 h each in short shifts; a solo survivor pumps about 2 h for their 2 L.

Design goals for survivors in poor condition *(guesses to test)*:

1. **Low force per stroke.** An energy recovery piston reuses the pressure in the brine, so each stroke needs far less force. Target a handle force a tired adult can hold for 10–15 minutes.
2. **Several ways to pump.** A long lever for two hands, a foot or leg mode for someone with injured arms, and a slow-and-steady rhythm rather than fast strokes.
3. **Usable lying down or one-handed.** Strap or clamp mounting to the boat so the user does not have to brace it.
4. **Small and light.** Keep the device as small as possible: handheld, target about 1 kg or less and about 20 × 8 × 6 cm, as in the concept spec *(guess)*.
5. **Ready on day one.** A sealed, pre-preserved membrane with a 5-year shelf life, a pre-filter against plankton and oil, and no setup beyond dropping the intake hose in the sea.
6. **Simple feedback.** Water goes straight into a bottle. The outlet (after the 0.2 µm filter) screws onto a standard drink bottle neck \*(28 mm PCO is the most common size, to confirm)\*, so survivors collect and keep the water without spilling it in waves. A clear bottle with marked levels shows how much they have made, and a salt indicator shows the water is safe.

**Bacteria barrier: 0.2 µm filter stage (required, standard rating).** The system includes a 0.2 µm filter on the fresh water outlet, after the RO membrane, so no bacteria reach the drinking water. It is a second barrier if a membrane or seal leaks, and adds little pumping effort there. It does not stop viruses; the RO membrane still does that.

A few forward osmosis bags remain a sensible add-on for a solo survivor too weak to pump at all.

## Open questions

- [ ] For how many days should the unit be designed?
- [ ] Lifeboat (rigid, enclosed) or life raft, or both?
- [ ] Target retail price per unit?
- [ ] Is SOLAS / USCG approval a goal, or is this for leisure sailors first?
- [ ] Can a weakened survivor pump about 2 h a day in short shifts at 1 L/h?

## Sources

- [Katadyn Survivor 06 product page](https://katadyn.com/fr/products/8013419-katadyn-survivor-06)
- [Katadyn Survivor 35 at Defender](https://defender.com/en_us/katadyn-survivor-35-watermaker-8019948)
- [Practical Sailor SeaPack review](https://www.practical-sailor.com/?p=2464)
- [Aquamate Solar Still at Force 4](https://www.force4.co.uk/item/Aquamate/Solar-Still/DXG)
- [Aquamate Solar Still at AM Nautical](https://amnautical.com/products/aquamate-inflatable-solar-still-desalinator-liferaft)
- [US2600719A seawater desalting composition](https://patents.google.com/patent/US2600719)
- [Science Museum Permutit desalination apparatus](https://collection.sciencemuseumgroup.org.uk/objects/co8064495/permutit-sea-water-desalination-apparatus-london-england-1940-1945-desalination-apparatus)
- [Lifeboat vs life raft provisions (LSA Code summary)](https://merchantmarinehub.blogspot.com/2025/09/lifeboat-vs-life-raft-provisions-solas.html)
- [How long can a human survive adrift at sea](https://www.crisis-medicine.com/how-long-can-a-human-survive-adrift-at-sea/)
