# Child Vaccination Reminder System: Problem Analysis

**Module:** PROG101 Principles of Programming Logic and Design
**SDG:** 3 (Good Health and Well-being)

## 1. The problem
Many children in Sierra Leone miss vaccines, receive them late or do not finish the schedule. An analysis of the 2019 Demographic and Health Survey found that about 43% of children aged 12–23 months were unvaccinated or not fully vaccinated [1].

## 2. Who is affected
- **Children**, who are left exposed to diseases such as measles, polio and tuberculosis.
- **Parents and caregivers**, who face the cost, time and worry of a sick child.
- **Health workers**, who must trace children who missed visits and treat preventable illness.
- **The community**, because disease spreads more easily when many children are unprotected.

## 3. Why it happens
- Clinics are far from some families [2].
- Some caregivers do not know enough about the benefits of vaccines [2].
- Caregivers may forget, delay or be busy with work.
- A lost vaccination card makes it hard to know what is due.
- Vaccine shortages or health worker strikes can cause missed visits [3].

## 4. What happens as a result
- Children can catch preventable diseases, become disabled or die.
- Outbreaks, for example of measles, become more likely.
- Families spend money on treatment.
- Clinics face extra pressure.

## 5. Proposed solution
A system that records each child's date of birth and vaccines received, then shows which vaccines are completed, due, upcoming or missed. It helps with forgetting and lost records. It cannot by itself fix distance or vaccine shortages.

## 6. Modules

```mermaid
flowchart TD
    A[MainMenu] --> B[RegisterChild]
    A --> C[CalculateAge]
    A --> D[CheckVaccines]
    A --> E[DisplayReminder]
    A --> F[RecordVaccine]
```

| Module | Input | Processing | Output |
|---|---|---|---|
| MainMenu | User's choice | Calls the chosen module in a loop until Exit | Menu |
| RegisterChild | Name, date of birth, caregiver phone | Checks the details are valid and saves them | Child record |
| CalculateAge | Date of birth, today's date | Finds the difference | Age in weeks |
| CheckVaccines | Age, vaccines received, schedule | Loops through the schedule and compares | Status of each visit |
| DisplayReminder | Visit statuses | Selects due and missed visits | Reminder message |
| RecordVaccine | Vaccine name, date given | Updates the child's record | Updated history |

## 7. Computational thinking

### 7.1 Decomposition
The big problem, "children miss vaccines", is split into smaller tasks:
1. Register the child.
2. Work out the child's age.
3. Compare the vaccines received with the schedule.
4. Show a reminder.
5. Record each new vaccine.

### 7.2 Pattern recognition
- Every child follows the same routine schedule for their area.
- Every visit has a due age and is either received or not.
- The same check therefore repeats for each visit and each child, so a loop can be used.

### 7.3 Abstraction
| Details kept | Details left out |
|---|---|
| Date of birth | Child's height and appearance |
| Vaccines received | Family income |
| Due age of each visit | How each vaccine is made |
| Caregiver's name and phone | Caregiver's occupation |

## References
1. Immunization Economics (2025). *Study maps determinants of missed childhood vaccinations across Sierra Leone.* https://immunizationeconomics.org/recent-activity/2025/10/21/study-maps-determinants-of-missed-childhood-vaccinations-across-sierra-leone/
2. *Social Signaling and Childhood Immunization: A Field Experiment in Sierra Leone.* https://pmc.ncbi.nlm.nih.gov/articles/PMC11461810/
3. *Using immunisation caregiver journey interviews to understand and optimise vaccination uptake: lessons from Sierra Leone.* https://www.researchgate.net/publication/351924937
