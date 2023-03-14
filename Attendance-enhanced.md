By Jib.

I want to build tooling to improve the op attendance process, some of which
could have a big impact on how we interact with previous operations.

In this document, I will first present the code that's mostly ready and low-value on its own, then describe how building on this small foundation, small amount of code could add big interactivity to our after-action reviews of missions.

## Attendance capture process

Currently, attendance is captured by

```mermaid
flowchart LR

A[Posts in #attendance] --> B[Manual insert into Google Sheet]
A --Alternative--> C[Discord bot captures] --Insert into Database--> D[View ops in database viewer]

```

The new [zeusops-attendance-bot](https://github.com/OverkillGuy/zeusops-attendance-bot) is already capable of reading both new `#attendance` messages and historical messages of that room.

It [can parse individual attendance lines](https://github.com/OverkillGuy/zeusops-attendance-bot/blob/main/src/zeusops_attendance_bot/parsing.py), and deduce entire operations by splitting by `====` message separators, [turning it into Operation objects](https://github.com/OverkillGuy/zeusops-attendance-bot/blob/ef591e5d01917a64e58511378c4f6133e5cff52d/src/zeusops_attendance_bot/models.py#L92).
We've also got code to [turn those objects into database entries](https://github.com/OverkillGuy/zeusops-attendance-bot/blob/ef591e5d01917a64e58511378c4f6133e5cff52d/src/zeusops_attendance_bot/database.py#L33) (SQLite file-backed database).

This database can easily be explored as website using [datasette](https://datasette.io), see below for examples

![Attendance details for a single op](pictures/attendance/

![Attendance details for a single op](pictures/attendance/attendance_detail.png)
*Attendance details for a single op*


![Detailed view of a single op, links to attendance](pictures/attendance/operation_detail.png)
*Detailed view of a single op, links to attendance*


![List of all operations we loaded](pictures/attendance/operation_lists.png)
*List of all operations we loaded*


![Attendance details for a single user, over time](pictures/attendance/user_attendance_sql.png)
*Attendance details for a single user, over time*

![Count of Zeusops members per country](pictures/attendance/user_countries.png)
*Count of Zeusops members per country*

![Detailed view of a single user's info, linking to attendance](pictures/attendance/user_detail.png)
*Detailed view of a single user's info, linking to attendance*


## TODO: Cool improvements

To be continued
