# Use Case: Releasing a Room

Group Members - Guy Coccimiglio Justin Rhude Michael Thomas

## Revision History

|     Version     |    Date      | Description  |            Author             |
| --------------- | ------------ | ------------ | ----------------------------- |
| Inception draft | Feb 11, 2017 | First draft. | Michael Thomas                |
| Iteration 2 | March 20, 2017 | Second draft. | Guy Coccimiglio                |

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

1. User logs into their account.
2. System retrieves the active bookings held by the user.
3. Student selects the current booking from their list of active bookings.
4. Student selects to release the room from booking.
5. System removes the booking from the list of bookings
6. System returns the user to their dashboard
7. User logs out.

# Main Failure Scenario:
1. User logs into their account.
2. System retrieves the active bookings held by the user.
3. Student selects the current booking from their list of active bookings.
4. Student selects to release the room from booking.
5. System fails  to remove the booking from the list of bookings
6. System ensures original bookings are not altered
7. System returns the user to their dashboard
8. User can try again or log out.