# Use Case: Booking a Room (Admin)

Group Members - Guy Coccimiglio Justin Rhude Michael Thomas

## Revision History

|     Version     |    Date      | Description  |            Author             |
| --------------- | ------------ | ------------ | ----------------------------- |
| Inception draft | Feb 10, 2017 | First draft. | Justin Rhude                  |

### Scope: 
Room Booking application

### Level: 
User Goal

### Primary Actor: 
Admin

### Stakeholders and Interests:

- Students: Wants quick and easy access, automatic conflict resolution, and live updates.
- Faculty: Wants to be able to book rooms on a weekly basis, 
- Admin: Wants an easy to use interface to manage users and room bookings, wants to be able to add new rooms easily.
- School Registrar: Wants to be able to keep track of what rooms are being used, and what rooms are free.

### Preconditions: 
Admin has identified with a login or student card.

### Success Guarentee(or Postconditions): 
Admin logs out after completing the booking, conflicts are resolved successfully, confirmation showing successful room booking is displayed.

## Main Success Scenario (or Basic Flow):

1. Admin starts new room booking session.
2. Admin selects the room and the date they wish to reserve it.
3. System locks the time slot in order to prevent conflicts.
4. System retrieves the current bookings for the given room and date, and displays the information to the student.
5. Admin selects a slot to reserve and the amount of time they need it for.
6. System confirms the chosen time. If there is already a booking, system confirms that the admin wishes to override.
7. System displays a confirmation of the room being successfully booked.
8. Admin can choose to book other rooms or times using this session.
9. Admin logs out.