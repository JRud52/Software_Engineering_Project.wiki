# Testing

Group Members - Guy Coccimiglio Justin Rhude Michael Thomas

## Revision History

|     Version     |    Date      | Description  |            Author             |
| --------------- | ------------ | ------------ | ----------------------------- |
| Inception draft | Feb 12, 2017 | First draft. | Michael Thomas                |

## Functionality Tested

The functionality we chose to test was booking rooms. We decided that it would be the best thing to test since it is the most important part of the application. The software is meant to allow users to book rooms as its primary function, so it would be the essential function to test and get running perfectly. 

## The Test Cases

The test cases were chosen to cover the possible inputs that the user could choose. 

Boundary Value testing was not helpful, since the user never actually enters any values. They select from the times displayed to them, so they are never able to go beyond the upper or lower boundaries of the system. We did, however, test the min and max times just to be sure.

Partitioning was incredibly helpful in testing the software. One equivalence class are the dates. Since every date has the same range of times, there were no reason to test more than one day. Each day would have the same exact functionality when it came to booking rooms. There would be no difference in outcomes. 


### Test Case 1 (RB1)

RB1 is booking a room with a start time that does not take place during a current booking, and an end time that takes place after the start time and doesn't take place during a current booking. The expected output would be no conflicts and a successful room booked.

For the sake of the testing we used April 7th, start time 10:00 AM and end time 3:00 PM.

### Test Case 2 (RB2)

RB2 is booking a room with an end time that takes place before the start time. This is tested because, logically, a user should not be able to have an end time that takes place before a start time. The expected output would be a conflict and a unsuccessful room booking.

For the sake of the testing we used the same day, April 7th. We selected 5:00 PM as the start time and 4:00 PM as the end time.

### Test Case 3 (RB3)

RB3 is booking a room with a start time that takes place during a current booking. This is tested to prevent double bookings of the rooms. The expected output would be a conflict and an unsuccessful room booking.

For the sake of the testing we used the same day, April 7th. We selected a start time of 2:00 PM and an end time of 5:00 PM. There was already a room booked from 10:00 AM till 3:00 PM.

### Test Case 4 (RB4)

RB4 is booking a room with an end time that takes place during a current booking. This is tested to prevent double bookings of the rooms. The expected output would be a conflict and an unsuccessful room booking.

For the sake of the testing we used the same day, April 7th. We selected a start time of 9:00 AM and an end time of 1:00 PM. There was already a room booked from 10:00 AM till 3:00 PM.

### Test Case 5 (RB5)

RB5 is booking a room using the minimum value for the start time (8:30 AM) as well as the maximum value for end time (10:30 PM). This allows us to test the minimum and maximum boundaries of the system, as well as the longest period of time the room can be booked for. The expected output would be a successful booking.

## Testing Results

|   Test Case   |        Expected Output        |        Actual Output        |
| ------------- | ----------------------------- | --------------------------- |
| RB1           | Successful Booking            | Successful booking          |
| RB2           | Conflict / Unsuccessful       | Conflict / Unsuccessful     |
| RB3           | Conflict / Unsuccessful       | Conflict / Unsuccessful     |
| RB4           | Conflict / Unsuccessful       | Conflict / Unsuccessful     |
| RB5           | Successful Booking            | Successful Booking          |

