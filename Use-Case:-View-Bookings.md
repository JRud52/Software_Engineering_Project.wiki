Group Members - Guy Coccimiglio Justin Rhude Michael Thomas

## Revision History

|     Version     |    Date      | Description  |            Author             |
| --------------- | ------------ | ------------ | ----------------------------- |
| Inception draft | Feb 10, 2017 | First draft. | Guy Coccimiglio               |

### Scope: 
Room Booking application

### Level: 
User Goal

### Primary Actor: 
General User (Student/Faculty/Administrator)

### Stakeholders and Interests:

- Students: Wants to quickly determine if a room is booked
- Faculty: Wants to quickly find a suitable empty room
- Admin: Wants to see the status of all rooms at any given time
- School Registrar: Wants to be able to keep track of what rooms are being used, and what rooms are free.

### Preconditions: 
The user has navigated to the booking application website 

### Success Guarentee(or Postconditions): 
The user has left the view bookings section of the website after finding the status of the room they are interested in.

## Main Success Scenario (or Basic Flow):

1. User enters the view bookings section of the site
2. User provides specific room number of query information to identify one or more rooms
3. User provides the date(s) which they are interested in viewing
4. System retrieves the current bookings for the given room(s), and displays the information to the user.
5. User can alter the query data to filter the results.

## Extensions (or Alternative Flows): 
Spontaneous live updates of booking information may be required in the event that a different user booked one or more of the rooms that are currently being viewed by a different user.

1. User enters the view bookings section of the site
2. User provides specific room number of query information to identify one or more rooms
3. User provides the date(s) which they are interested in viewing
4. System retrieves the current bookings for the given room(s), and displays the information to the user.
5. System receives update notice
6. System updates bookings to reflect the changes
7. System informs the user that a change has occurred