# Noah: emergency hand-pumped seawater purifier

Backup of the Noah project's working documents.

Goal: a small hand-pumped reverse osmosis purifier for 1 to 4 survivors in a liferaft or small boat, usable by people who are cold, injured and exhausted.

## Decisions so far (2026-12-13)

- Hand pump only (reverse osmosis with energy recovery).
- Sized for 1 to 4 people.
- Daily target 2 L of fresh water per person.
- Keep the device small; fresh water is collected straight into a bottle.
- Used on a soft liferaft floor: pumped by hand or lap-held, never braced against the ground.
- P1 (2026-12-17): batch pump-and-lock cycle with spring-loaded chamber, spring lock, gauge and manual brine dump; about 0.5 L/h. Choice between P1 batch and P0 continuous is still open.
- Feasibility (2026-12-17): continuous pump needs an energy-recovery piston and about a 6:1 lever for 40 N or less at the grip; seawater RO needs about 55 bar; fresh water target 600 mg/L typical, 1,000 mg/L worst case.
- Material cost (2026-12-17): parts about $1,400 (P0) and $1,500–1,650 (P1) for a prototype; about $70 and $95–110 at volume. P1 pressure store: gas accumulator, not disc springs.
- P2 (2026-12-19): pushed to the limit: titanium and ceramic pressure core, SW30XHR-class membrane, failure-mode review with spares and redundancy, about 0.8 kg; parts about $3,000–5,000 prototype, $120–180 at volume (estimates).
- 0.2 µm bacteria filter on the fresh-water outlet is the design standard.
- Design must handle salt build-up: crossflow at ~10% recovery, fresh-water flush valve, pressure warning pin.

## Contents

- `docs/concept-spec.md`: concept spec (live version: https://claude.ai/artifact/BH3SGBwTBSDzPHN6gRgrBd)
- `docs/desalination-methods-compared.md`: methods comparison (live version: https://claude.ai/artifact/68UjSEkG7icWVfAnDfiJf9)

- `blueprints/noah-p1-batch-blueprint.dc.html`: P1 batch pump-and-lock blueprint source
- `blueprints/noah-p0-blueprint.dc.html`: P0 prototype blueprint source (live version: https://claude.ai/artifact/WTAUTogzjaiXq5zH18ZM9i)

The live docs are the source of truth; these files are dated snapshots.
