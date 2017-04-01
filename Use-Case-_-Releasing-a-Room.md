# Use Case: Releasing a Room

Group Members - Guy Coccimiglio Justin Rhude Michael Thomas

## Revision History

|     Version     |    Date      | Description  |            Author             |
| --------------- | ------------ | ------------ | ----------------------------- |
| Inception draft | Feb 11, 2017 | First draft. | Michael Thomas                |

### Scope: 
Room Booking application

### Level: 
User Goal

### Primary Actor: 
Student

### Stakeholders and Interests:

- Students: Wants to be able to release a room when they are finished, and to be able to get a room if it is empty.
- Faculty: Wants room booking to be as efficient as possible; rooms that are not being used should be released to other users.
- Admin: Wants releasing a room to be as user friendly as possible. 
- School Registrar: Wants users to know that releasing a room should be done when finished early.

### Preconditions: 
Student has identified with a login or student card. Student has finished using the room early.

### Success Guarantee(or Post-conditions): 
The user has left the view bookings section of the website after releasing the room they have booked. The student logs out successfully

## Main Success Scenario (or Basic Flow):

1. User logs into their session of the view bookings section of the site.
2. Student selects the current room they have booked.
3. System retrieves the current bookings for the given room and date, and displays the information to the student.
4. Student selects to release the room from booking.
5. System displays a confirmation of the room being released.
6. System broadcasts that the room is free to all other sessions.
7. Student logs out.
