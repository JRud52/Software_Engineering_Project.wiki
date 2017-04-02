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

### Test Case 1 (RB1)

RB1 is booking a room with a start time that does not take place during a current booking, and an end time that takes place after the start time and doesn't take place during a current booking. The expected output would be no conflicts and a successful room booked.

### Test Case 2 (RB2)

RB2 is booking a room with an end time that takes place before the start time. This is tested because, logically, a user should not be able to have an end time that takes place before a start time. The expected output would be a conflict and a unsuccessful room booking.

### Test Case 3 (RB3)

RB3 is booking a room with a start time that takes place during a current booking. This is tested to prevent double bookings of the rooms. The expected output would be a conflict and an unsuccessful room booking.

### Test Case 4 (RB4)

RB4 is booking a room with an end time that takes place during a current booking. This is tested to prevent double bookings of the rooms. The expected output would be a conflict and an unsuccessful room booking.

## Testing Results

|   Test Case   |        Expected Output        |        Actual Output        |
| ------------- | ----------------------------- | --------------------------- |
| RB1           | Successful Booking            | Successful booking          |
| RB2           | Conflict / Unsuccessful       | Conflict / Unsuccessful     |
| RB3           | Conflict / Unsuccessful       | Conflict / Unsuccessful     |
| RB4           | Conflict / Unsuccessful       | Conflict / Unsuccessful     |
