# Rationale: Child Vaccination Reminder System

[Your name] · [Your student ID] · PROG101 Principles of Programming Logic and Design

## a) Problem Description

Many children in Sierra Leone miss vaccines, receive them late or do not complete the routine schedule. A child who misses a dose is left exposed to diseases such as measles, polio and tuberculosis. Caregivers may forget a visit date, lose the vaccination card or not know which vaccine comes next. Without a simple way to check, a missed visit can go unnoticed until the child is ill.

The people affected are young children, their parents and caregivers, health workers who must follow up missed visits, and the wider community, where disease spreads more easily when many children are unprotected.

## b) Background

The routine schedule used in this design has visits at birth, 6 weeks, 10 weeks, 14 weeks, 9 months and 15 months. Some districts also give malaria vaccine doses, which this design leaves out. The current schedule should therefore be confirmed with a clinic.

An analysis of the 2019 Sierra Leone Demographic and Health Survey found that about 43% of children aged 12 to 23 months were unvaccinated or not fully vaccinated (Immunization Economics, 2025). These figures describe 2019 and may not reflect the situation today.

Several causes contribute to the problem. Some families live far from clinics, and some caregivers do not know enough about the benefits of vaccination. Work and household duties can delay visits. Vaccine shortages and health worker strikes can also cause children to miss doses. A reminder system can help with forgetting and record keeping, but it cannot remove every one of these causes.

## c) Community Impact

The system is intended to help caregivers attend visits on time and to make missed visits easier to follow up. Children are the main beneficiaries, since timely vaccination protects them from preventable illness. Families may avoid the cost and worry of treatment. Health workers gain a clear record of what each child has received, and communities benefit from a lower risk of outbreaks.

These are expected benefits. The system is a logical design and has not been tested in a community.

Long-term sustainability would depend on training health workers and community volunteers, updating the schedule when official guidance changes, working with local clinics and the Ministry of Health, and planning for electricity, devices and data protection.

## d) Proposed Solution

The proposed Child Vaccination Reminder System records a child's name, date of birth, caregiver's phone number and vaccine visits received. It calculates the child's age in weeks, compares it with the schedule and gives each visit one of four statuses:

- **Completed:** the visit has been recorded.
- **Upcoming:** the child has not yet reached the due age.
- **Due:** the child is within the 4-week reminder window.
- **Missed:** the reminder window has passed.

When any visit is Due or Missed, the caregiver is advised to take the child to the clinic. The 4-week window is a design setting and not a medical rule. The system is divided into modules for the main menu, child registration, vaccine checking, reminders and recording visits, supported by functions that calculate age and decide the status.

The current design handles one child at a time. Future improvements could include support for many children, voice reminders in Krio and offline record storage.

## e) Computational Thinking Process

**Decomposition** divided the large problem of missed vaccines into smaller tasks: registering the child, finding the age, checking the schedule, showing reminders and recording new visits.

**Pattern recognition** showed that every visit has a due age and is either received or not. The same test can therefore be repeated for each visit using a loop.

**Abstraction** kept only the details needed to make a decision, such as date of birth and visits received. Details such as family income or the child's appearance were left out.

**Algorithm design** arranged the steps in a clear order, from entering the child's details to displaying the result.

## f) Algorithm Design

The algorithm starts by collecting the child's details and calculating the age in weeks. It then examines each visit in turn. A received visit is marked Completed. Otherwise, a child younger than the due age is marked Upcoming, a child within the reminder window is marked Due, and any other child is marked Missed. After all visits have been checked, the results are displayed.

The design uses all the main control structures. Sequence orders the steps, decisions select a status, and repetition handles the menu, the list of visits and input validation. Boolean logic identifies whether a clinic visit is needed. Constants hold the number of visits, due weeks and reminder window, while variables of string, integer, date and Boolean types hold the child's information.

The pseudocode presents the modular version of the design. The Flowgorithm flowchart follows the same decisions in a single main function. One difference is that the flowchart asks for the child's age in days, while the pseudocode calculates age from the date of birth.

## g) SDG Alignment

The main goal supported is **SDG 3, Good Health and Well-being**, because the system helps children receive vaccines on time. It supports Target 3.2 on ending preventable deaths of young children and Target 3.8 on universal health coverage, including access to vaccines. It also links to SDG 4 through simple health information and to SDG 10 by aiming to include families who are harder to reach.

## h) Open Source Justification

Making the solution open source would allow local developers, students and health organisations to study, correct and adapt it. There would be no licence fee, although devices, hosting, training and support would still cost money. Open development could help Sierra Leone build local skills and avoid depending on one supplier. Community members could contribute translations, testing, documentation and feedback from real clinic use.

## i) Digital Public Goods Justification

The system could become a Digital Public Good if it is developed into a working product that meets the DPG Standard. This includes relevance to the SDGs, an approved open licence, clear ownership, documentation, protection of privacy and a design that does no harm. Sharing it openly would let clinics and communities reuse it for public benefit.

Children's health records are sensitive. The code may be open, but personal information must remain private and be accessed only by authorised people. At present the project is a design and is not a recognised Digital Public Good.
