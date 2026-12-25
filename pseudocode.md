# Child Vaccination Reminder System: Pseudocode

The system handles one child at a time. Malaria vaccine visits are not included, so confirm the current schedule for your district with a clinic.

```
PROGRAM ChildVaccinationReminder

CONSTANT INTEGER TOTAL_VISITS = 6
CONSTANT INTEGER GRACE_WEEKS = 4      // design setting, not a medical rule

// Routine schedule (9 months is about 39 weeks, 15 months about 65)
CONSTANT STRING  VISIT_NAME[1..6] = ["Birth", "6 weeks", "10 weeks",
                                     "14 weeks", "9 months", "15 months"]
CONSTANT INTEGER DUE_WEEK[1..6]   = [0, 6, 10, 14, 39, 65]

DECLARE childName, caregiverPhone : STRING
DECLARE dateOfBirth : DATE
DECLARE received[1..6] : BOOLEAN
DECLARE isRegistered : BOOLEAN
DECLARE choice : INTEGER


MODULE MainMenu()
    isRegistered = FALSE
    REPEAT
        DISPLAY "1. Register child"
        DISPLAY "2. Check vaccines"
        DISPLAY "3. Record a vaccine visit"
        DISPLAY "4. Exit"
        INPUT choice

        IF choice == 1 THEN
            CALL RegisterChild()
        ELSE IF (choice == 2 OR choice == 3) AND NOT isRegistered THEN
            DISPLAY "Register a child first"
        ELSE IF choice == 2 THEN
            CALL CheckVaccines()
        ELSE IF choice == 3 THEN
            CALL RecordVaccine()
        ELSE IF choice != 4 THEN
            DISPLAY "Invalid choice"
        END IF
    UNTIL choice == 4
END MODULE


MODULE RegisterChild()
    INPUT childName, caregiverPhone
    REPEAT
        INPUT dateOfBirth
        IF dateOfBirth > TODAY THEN
            DISPLAY "Date of birth cannot be in the future"
        END IF
    UNTIL dateOfBirth <= TODAY

    FOR i = 1 TO TOTAL_VISITS
        received[i] = FALSE
    END FOR
    isRegistered = TRUE
    DISPLAY "Child registered"
END MODULE


FUNCTION CalculateAge(birthDate : DATE) RETURNS INTEGER
    RETURN DaysBetween(birthDate, TODAY) DIV 7    // whole weeks
END FUNCTION


FUNCTION GetStatus(visit, ageInWeeks : INTEGER) RETURNS STRING
    IF received[visit] THEN
        RETURN "COMPLETED"
    ELSE IF ageInWeeks < DUE_WEEK[visit] THEN
        RETURN "UPCOMING"
    ELSE IF ageInWeeks <= DUE_WEEK[visit] + GRACE_WEEKS THEN
        RETURN "DUE"
    ELSE
        RETURN "MISSED"
    END IF
END FUNCTION


MODULE CheckVaccines()
    DECLARE ageInWeeks : INTEGER
    DECLARE status : STRING
    ageInWeeks = CalculateAge(dateOfBirth)

    FOR i = 1 TO TOTAL_VISITS
        status = GetStatus(i, ageInWeeks)
        CALL DisplayReminder(VISIT_NAME[i], status)
    END FOR
END MODULE


MODULE DisplayReminder(visitName, status : STRING)
    DISPLAY visitName, " visit: ", status
    IF status == "DUE" OR status == "MISSED" THEN
        DISPLAY "Please take ", childName, " to the clinic"
    END IF
END MODULE


MODULE RecordVaccine()
    DECLARE visit : INTEGER
    INPUT visit    // 1 to 6
    IF visit >= 1 AND visit <= TOTAL_VISITS THEN
        IF CalculateAge(dateOfBirth) >= DUE_WEEK[visit] THEN
            received[visit] = TRUE
            DISPLAY "Visit recorded"
        ELSE
            DISPLAY "Child is too young for this visit"
        END IF
    ELSE
        DISPLAY "Invalid visit number"
    END IF
END MODULE


BEGIN
    CALL MainMenu()
END
```
