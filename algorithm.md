# Child Vaccination Reminder System: Algorithm Design

## Algorithm
1. Start.
2. Enter the child's details.
3. Calculate the child's age in weeks.
4. Take the first visit in the schedule.
5. If it has been received, mark it **Completed**.
6. Otherwise, if the child is younger than the due age, mark it **Upcoming**.
7. Otherwise, if the child is within the reminder window, mark it **Due**.
8. Otherwise, mark it **Missed**.
9. Repeat steps 5 to 8 for each remaining visit.
10. Display the results and advise a clinic visit for any due or missed vaccine.
11. Stop.

The reminder window is a design setting (for example, 4 weeks), not a medical rule.
