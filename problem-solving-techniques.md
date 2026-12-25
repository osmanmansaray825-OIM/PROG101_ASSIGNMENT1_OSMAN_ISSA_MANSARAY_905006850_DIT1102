# Child Vaccination Reminder System: Logical Problem-Solving Techniques

## 1. Techniques applied to each problem

| Problem | Technique | How it is applied | What it cannot solve |
|---|---|---|---|
| Caregivers forget or delay visits | Decision making (IF / ELSE) | Each visit is marked Completed, Upcoming, Due or Missed, and a reminder is shown | The caregiver still has to attend |
| Vaccination cards get lost | Input, Process, Output | Vaccines are recorded, stored and displayed when needed | Past records must be re-entered correctly |
| Some caregivers know little about vaccines | Step-by-step reasoning | The report states clearly what is due and what to do next | Health education is still needed |
| Clinics are far from some families | Working backwards | Start from the due date and plan the journey before it | The distance stays the same |
| Vaccine shortages or strikes | Exception handling | A visit that did not happen stays unrecorded, so it remains Due or becomes Missed | The system cannot supply vaccines |

Working backwards is something the caregiver or health worker does using the reminder. The current design does not plan journeys.

## 2. General techniques used

### Divide and conquer
The system is split into modules: register, calculate age, check vaccines, display reminder and record vaccine.

### Repetition
A loop applies the same check to every visit.

### Boolean logic
A clinic reminder is needed if a visit is Due **OR** Missed.

### Input validation
A date of birth in the future and a visit number outside 1 to 6 are rejected.

### Desk checking
The pseudocode is traced by hand with example ages to confirm that each decision gives the expected status.
