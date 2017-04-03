# Use Case: Booking a Room (Faculty)

Group Members - Guy Coccimiglio Justin Rhude Michael Thomas

## Revision History

|     Version     |    Date      | Description  |            Author             |
| --------------- | ------------ | ------------ | ----------------------------- |
| Inception draft | Mar 17, 2017 | First draft. | Justin Rhude                  |
| Second Iteration | Mar 21, 2017 | First draft. | Guy Coccimiglio                 |

### Scope: 
Room Booking application

### Level: 
User Goal

### Primary Actor: 
Faculty

### Stakeholders and Interests:

- Students: Wants quick and easy access, automatic conflict resolution, and live updates.
- Faculty: Wants to be able to book rooms on a weekly basis, 
- Admin: Wants an easy to use interface to manage users and room bookings, wants to be able to add new rooms easily.
- School Registrar: Wants to be able to keep track of what rooms are being used, and what rooms are free.

### Preconditions: 
Faculty has identified with a login or student card.

### Success Guarantee(or Postconditions): 
Faculty logs out after completing the booking, conflicts are resolved successfully, confirmation showing successful room booking is displayed.

## Main Success Scenario (or Basic Flow):

1. Faculty starts new room booking session.
2. Faculty selects the room and the date they wish to reserve it.
3. Faculty locks the time slot in order to prevent conflicts.
4. Faculty retrieves the current bookings for the given room and date, and displays the information to the student.
5. Faculty selects an open slot to reserve and the amount of time they need it for.
6. System confirms that there are no conflicts and books the room for the given times.
7. System displays a confirmation of the room being successfully booked.
8. Faculty can choose to book other rooms or times using this session.
9. Faculty logs out.

## Main Failure Scenario:
1. Faculty starts new room booking session.
2. Faculty selects the room and the date they wish to reserve it.
3. Faculty locks the time slot in order to prevent conflicts.
4. Faculty retrieves the current bookings for the given room and date, and displays the information to the student.
5. Faculty selects an open slot to reserve and the amount of time they need it for.
6. System confirms that there are no conflicts and books the room for the given times.
7. System displays a confirmation of the room being successfully booked.
8. Faculty can choose to book other rooms or times using this session.
9. Faculty logs out.