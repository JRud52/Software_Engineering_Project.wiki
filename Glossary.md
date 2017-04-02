# Glossary

Group Members - Guy Coccimiglio Justin Rhude Michael Thomas

## Revision History

|     Version     |    Date      | Description  |            Author             |
| --------------- | ------------ | ------------ | ----------------------------- |
| Inception draft | Feb 12, 2017 | First draft. | Justin Rhude                  |
| Second revision | Mar 23, 2017 | Final version. | Justin Rhude                  |

## Terms

### General
- Booking - Setting a room to the booked state at a specific time and date.
- Viewing - Checking the state of a room at a given time and date.
- Reserving - Setting a room to the booked state at a specific time and date.
- Priority - If a conflict arises, priority determines who gets the time slot. Admins have priority over Faculty, who have priority over Students. 

### Actors
- Student - A person that is enrolled in classes at the university.
- Faculty - A person that is employed by the university.
- Admin - A person that has the ability to create users and override the reservation of rooms.

### ASP.net Terms
- Model - Class that stores the data from the database table with matching data-fields.
- View - Class that creates the visual interface. 
- Controller - Manipulates the model and view classes to create the functionality of the app.

### Class Terms
- BookingView - View that displays the form to book a room.
- BookingController - Controller that adds, alters, and removes bookings.
- BookingModel - Model that stores the data from the bookings table in the database.
- Time Slot - The specific time chunk for booking a room. Seperated into 1h 30min intervals to coincide with classes.
- CalendarView - View that displays the calendar information in a visual way to the user.
- CalendarController - Controller that converts the data from the CalendarModel into a format usable to the CalendarView.
- CalendarModel - Model that stores the data from the Room table of the database.
- LoginView - View that displays the form for a user to login.
- UserController - Controller that creates and destroys user sessions.
- UserModel - Model that stores the data from the users table in the database.
- Session - When a user logs in, the UserController creates a Session that allows that user to perform actions.

