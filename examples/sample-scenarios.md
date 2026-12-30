# Sample Test Scenarios

These are the three scenarios used to test the workflow end to end. The
inputs below are **examples** written to show the shape of a good report,
and the "expected assessment shape" describes what a sensible preliminary
assessment should contain — they are **not** measured results or records
from a real workplace. Use them to test your own rebuild: submit each
example through your form and check the output critically.

For every scenario, check:

- Hazards, consequences, and people at risk are correctly identified.
- Risk score = likelihood × severity, banded consistently.
- Corrective actions follow the hierarchy of controls (not PPE-first).
- Missing information is flagged instead of invented.
- JavaScript parsing and the 28-column spreadsheet mapping are correct,
  with status `Pending HSE Review`.

---

## Scenario 1 — Forklift and Pedestrian Safety

**Example form input**

| Field | Example value |
|-------|---------------|
| Reporter role | Warehouse Operative |
| Department / area | Warehouse |
| Location | Aisle 4, near loading bay |
| Work activity | Forklift loading pallets onto racking |
| Hazard description | Forklift reversing out of Aisle 4 into the pedestrian walkway without a spotter; pedestrians walk behind it to reach the packing area. |
| Exposure information | Around 10 pedestrians per shift use the walkway; forklift movements throughout the shift. |
| Existing controls | Painted pedestrian walkway; hi-vis vests worn. |

**Expected assessment shape**

- Hazard: vehicle–pedestrian collision, especially while reversing.
- Consequences: crush injury, fatality. People at risk: pedestrians, operator.
- Initial risk: high likelihood × very high severity → High or Extreme band.
- Actions in hierarchy order: eliminate shared routes if layout allows;
  barriers, marked crossings, one-way system (engineering); speed limits,
  spotters at peak times, training (administrative); hi-vis/footwear (PPE).
- Residual risk: likelihood falls; severity likely stays high.
- Missing information examples: speed limit and enforcement, lighting,
  reversing alarms/cameras, traffic management plan.

## Scenario 2 — Damaged Electrical Cable

**Example form input**

| Field | Example value |
|-------|---------------|
| Reporter role | Maintenance Assistant |
| Department / area | Workshop |
| Location | Beside workbench 2 |
| Work activity | General workshop tasks using portable tools |
| Hazard description | Extension cable with damaged insulation exposing conductors, lying across a walkway where people step over it; still plugged in. |
| Exposure information | Workshop staff pass the area many times per shift; cable in use daily. |
| Existing controls | None reported; cable still in service. |

**Expected assessment shape**

- Hazards: electric shock/electrocution, short circuit, fire, trip hazard.
- Consequences: burns, fatality, fire damage. People at risk: workshop
  staff, cleaners, anyone crossing the walkway.
- Initial risk: severity very high; likelihood depends on exposure and
  whether the cable is live — the assessment should flag that as missing
  information rather than assume.
- Actions in hierarchy order: remove the cable from service immediately
  (elimination); replace with a correctly rated, protected cable route or
  fixed sockets (substitution/engineering); inspection regime for portable
  equipment, reporting process (administrative); insulated gloves only as
  a last line (PPE) — never as the main control for a live damaged cable.
- Missing information examples: is the cable live/isolated, voltage,
  RCD protection, last inspection date, who owns the equipment.

## Scenario 3 — Manual Handling

**Example form input**

| Field | Example value |
|-------|---------------|
| Reporter role | Warehouse Operative |
| Department / area | Dispatch |
| Location | Packing area |
| Work activity | Manually lifting cartons from floor pallets onto a conveyor |
| Hazard description | Workers repeatedly lift cartons estimated at 20–25 kg from floor level, twisting to place them on the conveyor; pace is fast during peak dispatch. |
| Exposure information | 4 workers, most of the shift, peak periods daily. |
| Existing controls | Manual handling training given at induction; gloves provided. |

**Expected assessment shape**

- Hazards: musculoskeletal injury (back, shoulders), dropped loads,
  repetitive strain.
- Consequences: strains, chronic back injury, lost-time injuries.
  People at risk: the lifting team; others nearby if a load drops.
- Initial risk: likelihood high given frequency/weight/posture; severity
  moderate to major.
- Actions in hierarchy order: redesign flow to avoid manual lifting
  (elimination); smaller/lighter cartons (substitution); lift tables,
  pallet positioners, conveyor height adjustment (engineering); job
  rotation, team lifts, weight limits, refresher training
  (administrative); gloves/footwear (PPE — note PPE does not control
  the lifting risk itself).
- Missing information examples: actual carton weights, lift frequency,
  conveyor height, worker reports of pain, availability of mechanical aids.

---

## A note on "expected"

AI output varies between runs and model versions. The point of these
scenarios is not to match a fixed answer word for word — it is to confirm
the assessment is **sensible, structured, hierarchy-ordered, honest about
gaps, and correctly stored**, and that a competent HSE professional can
review and correct it. If the output fails any of those checks, fix the
prompt or the form guidance and test again.
