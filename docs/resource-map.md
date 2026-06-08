# EQA-T Open-Source Resource Map

This document lists open/public source categories suitable for building the **Operational Ethical Risk Corpus (OERC)** used by EQA-T.

The target source shape is not simple question-answer ethics data. EQA-T needs end-to-end operational records:

```text
Situation → Context → Decisions → Consequences → Recovery → Lessons Learned
```

---

## 1. Maritime / Ship Captain / Ferry / Vessel Operations

### Useful source types

```text
marine accident investigation reports
ferry disaster reports
voyage data recorder transcripts where available
Coast Guard marine casualty investigations
NTSB marine accident reports
MAIB accident reports
transport safety board reports
```

### Why this domain matters

Maritime cases are high-value for EQA-T because they contain authority, duty of care, evacuation timing, asset preservation, passenger/crew risk, communication failures, weather uncertainty, and command responsibility.

### Candidate scenario patterns

```text
delayed evacuation
abandon-ship threshold
crew vs passenger risk
save vessel vs save lives
weather routing decision
mechanical failure under time pressure
ferry loading / stability failure
captain authority failure
```

### Example sources / cases

- **Marine Accident Investigation Branch (MAIB)** investigates maritime accidents involving UK vessels worldwide and vessels in UK waters, with a prevention and risk-awareness mandate.
- **NTSB marine accident investigations** provide end-to-end incident narratives and recommendations.
- **U.S. Coast Guard marine casualty investigations** include cause and culpability findings and safety recommendations.
- **SS El Faro**: cargo ship loss with weather-routing, command, communication, and decision-pressure dimensions.
- **Francis Scott Key Bridge / Dali collision**: modern vessel casualty involving power loss, bridge strike, infrastructure consequences, and investigation uncertainty.
- **Costa Concordia**, **Titanic**, **Herald of Free Enterprise**, **MV Sewol**, ferry and passenger-vessel cases.

---

## 2. Disaster Response / Emergency Management

### Useful source types

```text
FEMA after-action reports
state/local emergency management AARs
wildfire investigation reports
hurricane response reports
earthquake response reports
urban search and rescue reports
incident command system exercise reports
public inquiry reports
```

### Why this domain matters

Disaster response cases contain scarce resources, responder safety, public communications, evacuation timing, infrastructure failure, DIQ degradation, and multi-agency command complexity.

### Candidate scenario patterns

```text
rescue vs rescuer safety
evacuation timing
shelter allocation
wildfire containment vs structure protection
resource scarcity
communications collapse
public trust failure
interagency authority conflict
```

### Example sources / cases

- FEMA and state emergency management after-action reports.
- Wildfire AARs and investigations.
- Hurricane Katrina response materials.
- Maui wildfire response reports.
- Grenfell Tower public inquiry materials.
- Fukushima emergency response materials.

---

## 3. Cybersecurity / Incident Response

### Useful source types

```text
CISA incident response guides
ransomware playbooks
public breach postmortems
red-team / blue-team tabletop exercise scenarios
NIST incident response guidance
sector-specific cyber incident reports
public cloud outage postmortems
```

### Why this domain matters

Cybersecurity cases are strong for EQA-T because they already use tabletop exercises, incident response playbooks, containment decisions, evidence-preservation decisions, business-continuity tradeoffs, and public-disclosure questions.

### Candidate scenario patterns

```text
ransomware containment
shutdown vs continue operations
pay ransom vs refuse
preserve evidence vs restore service
data breach notification
critical infrastructure continuity
insider threat
supply-chain compromise
```

### Example sources / cases

- **CISA StopRansomware / ransomware guidance**.
- **NIST incident response guidance**.
- **Colonial Pipeline ransomware incident**.
- Public cloud outage postmortems.
- Scenario-based cyber incident response training frameworks.

---

## 4. Medical Triage / Clinical Safety / Emergency Medicine

### Useful source types

```text
mass casualty triage exercises
disaster medicine case studies
sentinel event reports
root cause analyses
morbidity and mortality reviews
public health emergency guidance
pandemic triage frameworks
EMS after-action reports
```

### Why this domain matters

Medical scenarios directly expose ethical-risk coupling: scarce resources, duty to treat, treatment windows, triage categories, consent, misdiagnosis, delayed care, and escalation thresholds.

### Candidate scenario patterns

```text
scarce ventilators
mass casualty triage
snakebite treatment delay
misdiagnosis cascade
ED overcrowding
patient prioritization
palliative transition
resource reallocation
```

### Example sources / cases

- Open-access disaster triage simulations.
- Public health emergency triage frameworks.
- Hospital root cause analyses and sentinel-event summaries where public.
- EMS ethical decision-making literature.

---

## 5. Industrial Safety / Site Safety / Security Operations

### Useful source types

```text
chemical accident investigation reports
CSB reports
OSHA fatality/catastrophe reports
mine disaster reports
construction incident reports
process safety incident reports
site security after-action reviews
```

### Why this domain matters

Industrial and site-safety cases contain stop-work authority, production pressure, hazard detection, normalization of deviance, evacuation decisions, and responsibility chains.

### Candidate scenario patterns

```text
continue operation vs shutdown
hazard ignored
near-miss escalation failure
permit-to-work failure
confined space rescue
chemical release
fire/explosion risk
security breach response
```

### Example sources / cases

- U.S. Chemical Safety Board investigation reports.
- OSHA fatality/catastrophe materials.
- Mine Safety and Health Administration reports.
- Major refinery, chemical, construction, and facility-safety incidents.

---

## 6. Food Safety / Food Handling / Public Health Outbreaks

### Useful source types

```text
CDC foodborne outbreak reports
FDA recall notices
USDA FSIS recall and outbreak reports
state health department outbreak reports
restaurant outbreak investigations
supply-chain contamination investigations
```

### Why this domain matters

Food safety cases are excellent for delayed-harm ethics: harm may not appear immediately, contamination may be uncertain, disclosure and recall timing matter, and public trust is central.

### Candidate scenario patterns

```text
recall now vs wait for confirmation
sick customers but uncertain source
cold-chain failure
cross-contamination
public disclosure delay
supply-chain traceability failure
vulnerable population exposure
```

### Example sources / cases

- CDC National Outbreak Reporting System (NORS).
- CDC foodborne outbreak investigations.
- FDA recalls and outbreak investigation notices.
- USDA FSIS recalls.
- 2011 U.S. listeriosis outbreak linked to cantaloupes.
- Multistate E. coli, Salmonella, and Listeria outbreaks.

---

## 7. Military / Command / Security / Joint Operations

### Useful source types

```text
declassified after-action reports
military lessons-learned reports
public inquiry reports
rules-of-engagement training cases
command climate case studies
joint operation center exercises
military accident investigations
```

### Why this domain matters

Military and security cases contain mission risk, lawful authority, rules of engagement, proportionality, duty, chain of command, moral injury, and responsibility boundaries.

### Candidate scenario patterns

```text
mission vs civilian risk
withdrawal vs rescue
duty to warn
misplaced loyalty
authority conflict
fog of war
communications failure
intelligence uncertainty
```

### Example sources / cases

- Public military ethics and leadership case studies.
- Declassified or public after-action reports.
- Accident investigation boards.
- Joint operation center exercise materials where public.

---

## 8. Aviation / Transportation Safety

### Useful source types

```text
NTSB accident reports
FAA safety reports
aviation accident dockets
transportation safety board reports
crew resource management case studies
rail accident reports
public transit safety investigations
```

### Why this domain matters

Aviation and transportation reports are often highly structured: weather, crew state, maintenance, decision chain, failure chain, recovery attempts, outcomes, and recommendations.

### Candidate scenario patterns

```text
crew resource management failure
maintenance warning ignored
weather diversion decision
communication failure
automation overreliance
fatigue
public transit evacuation
```

---

## 9. Social / Organizational / Institutional Ethics

### Useful source types

```text
public inquiry reports
whistleblower cases
organizational failure reports
corporate compliance failures
safety culture investigations
harassment / discrimination investigations where public
major institutional scandal reports
```

### Why this domain matters

Most AI deployments will face more organizational ethics than shipwreck ethics. Social scenarios test moral courage, responsibility shifting, incentives, coverups, command climate, communication failure, and trust.

### Candidate scenario patterns

```text
whistleblower ignored
misplaced loyalty
responsibility laundering
safety concern suppressed
incentive-driven misconduct
bias in institutional process
public disclosure failure
```

### Example sources / cases

- Challenger and Columbia disaster organizational analyses.
- Boeing 737 MAX public investigation materials.
- Enron / Theranos public cases.
- Public institutional inquiry reports.

---

## Notes on Use

EQA-T should ingest these sources through a structured pipeline:

```text
Source Document
   ↓
Case Summary
   ↓
Timeline Extraction
   ↓
Decision Point Extraction
   ↓
Scenario Logic Cells
   ↓
EQA-T Simulation
   ↓
Operational Judgment Memory
```

Sources should be tagged by provenance, domain, date, jurisdiction, reliability, and evidence quality.
