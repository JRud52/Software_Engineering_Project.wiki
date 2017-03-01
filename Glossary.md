# Glossary

Group Members - Guy Coccimiglio Justin Rhude Michael Thomas

## Revision History

|     Version     |    Date      | Description  |            Author             |
| --------------- | ------------ | ------------ | ----------------------------- |
| Inception draft | Feb 12, 2017 | First draft. | Justin Rhude                  |

## Terms

### General
- Booking - Setting a room to the booked state at a specific time and date.
- Viewing - Checking the state of a room at a given time and date.
- Reserving - Setting a room to the booked state at a specific time and date.
- Priority - If a conflict arises, priority determines who gets the time slot. Admins have priority over Faculty, which has priority over Students. 

### Actors
- Student - A person that is enrolled in classes at the university.
- Faculty - A person that is employed by the university.
- Admin - A person that has the ability to create users and override the reservation of rooms.

### Class Terms
- BookingManager - Class that adds, alters, and removes bookings.
- Calendar - Object that contains an array of Months
- Month - Object that contains an array of Days
- Day - Object that conatins an array of TimeSlots
- Time Slot - The specific time chunk for booking a room. Seperated into 1h 30min intervals to coincide with classes.
- VisualCalendar - Class that gets and displays the calendar information in a visual way to the user.
- SessionManager - Class that creates and destroys sessions.
- Session - When a user logs in, the SessionManager creates a Session, with all the information of the user and booking data from that user.

- ViewRequest - Object that is sent by the SessionManager to the VisualCalendar to request the visualization data.
- BookingRequest - Object that is sent by the SessionManager to the BookingManager, in order to process a request to book a room.
