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


## First Objective: replace the attendance sheet via a bot


First, load all historical attendance from the Attendance sheet into database. See [zeusops-attendance-analysis scripts](https://github.com/OverkillGuy/zeusops-attendance-analysis), loading a CSV export of the sheet into database.

Second, enable the attendance bot, which will listen for attendance lines, check them (yelling in DMs for users to correct the line if it can't read it), and feed the result to database.

Just this, will enable us to avoid having to fill in the sheet.
Though note of course that rank up and down will still need manually entered, as I understand it's done manually, with only "suggestion" by the existing spreadsheet calculations.


## Second objective: Integrating AAR, briefing, streams for after-op banter

If we actually capture mission information in database, we can start to cross-reference data about the missions themselves, and we have _a lot_ of data about the missions we can use:

The After-Action Report("AAR", hosted at [aar.zeusops.com](https://aar.zeusops.com)), is more or less a recording of the operation, viewed from the top down.
Imagine if every time a mission completes, and attendance is posted, we store the link to the AAR replay in the mission info. That's neat, but it will get cooler...

The mission briefings are posted in `#event_briefings`, and could very well be "stapled" to the mission itself, alongside attendance. Screenshot of map or any item could of course be stored, to remind people what the mission was about.

We also have a few livestreams from different members, usually posted in `#game-content` as part of after-action banter. Some people stream the entire op, some people post little snippets, usually funny moments.
We could easily save those links by referencing them in database to the operation it came from. We could come back to a mission and list all available livestreams, picking one and reviewing the operation.


So, overall, we should embrace the attendance data as an opportunity to track data about our missions, making it all more interactive, and making mission reviews more fun, a few months down the line.

But it gets better...


## Third objective: up-to-the-second breakdown of action (AAR) and streams

Assuming we have both all the livestreams of an op, and the AAR recording, we can enable something that no one has ever seen before: jumping from mission review to individual streams.

This relies on [existing experimental scripts to parse the AAR's file format into raw data (user positions, shots, map markers)](https://github.com/OverkillGuy/zeusops-attendance-bot/tree/mission_recorder/src/zeusops_attendance_bot/mission_recording), which we already managed to dump into database, giving precise information about all the players' positions over time, and enemies etc.

So we could know up to the second, where people were, where they were looking.

Combine that with a tiny amount of extra information from each livestreams: a kind of "clap", the in-stream timestamp of something that's visible on the AAR, say when the second brief was called, or equivalent. With just that timestamp, it becomes possible to find the moment in a livestream when an action happened in the AAR replay.

Combined with information of who the streamer was = where the player was/where they were looking, it becomes possible to pause the AAR at a funny moment, and say "show me this moment from another angle", with the website returning the closest available streamer, along with a link to the precise timestamp in the stream when the action happened.

It needs emphasis: this kind of up-to-the-second jump between replays and livestreams has never been seen before, bringing a cool capability to the community, introducing a cool social aspect to mission review.
It is hoped that this kind of tech would bring new users due to the technical leaps this provides, although all the components listed above are meant to be open-source, free for all to use.

### Caveat: public data

The only point of doubt, which requires some community discussion, is that for the value described above to be realized, we will want to publicize the data: have the attendance viewer publically available, with links to all our streams, attendance records, etc.

This might be a big deal for some who don't want their nickname publicized, and associations to the community public.
Minor privacy impact, I hope, compared to the possible benefits in community outreach (new people joining because they see our technical edge, maybe?)
