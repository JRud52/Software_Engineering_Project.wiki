# Use Case: Releasing a Room

Group Members - Guy Coccimiglio Justin Rhude Michael Thomas

## Revision History

|     Version     |    Date      | Description  |            Author             |
| --------------- | ------------ | ------------ | ----------------------------- |
| Iteration 2 | March 20, 2017 | First draft. | Guy Coccimiglio                |

### Scope: 
Room Booking application

### Level: 
User Goal

### Primary Actor: 
Student

### Stakeholders and Interests:

- Student/Faculty: Wants to be able to extend a booking into the next time slot if their meeting/activity requires more time users.

### Preconditions: 
Student/Faculty has identified with a login or student card. Student already has a booking for the time-slot prior to the extension.

### Success Guarantee(or Post-conditions): 
A new booking is created with starting time equal to the end time of the previous booking and length of the standard 1.5 hours.

## Main Success Scenario (or Basic Flow):

1. User logs into their account.
2. System retrieves the active bookings held by the user.
3. Student selects the desired booking from their list of active bookings.
4. Student selects to extend the booking.
5. System creates a new booking in the time slot that follows the extended booking.
6. System automatically fills in the description for the new booking.
7. System updates the calendar and booking list with the new booking.
8. User logs out.

# Main Failure Scenario:
1. User logs into their account.
2. System retrieves the active bookings held by the user.
3. Student selects the desired booking from their list of active bookings.
4. Student selects to extend the booking.
5. System find a conflict with extending the booking
6. System prints error message to the user.
7. System returns the user to the original dashboard.
8. User logs out.