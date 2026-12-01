# PSHS-BRC Campus Gaming Session Tracker

## Team Members

Sofia Rose F. Catimbang

## Project Description

The PSHS-BRC Campus Gaming Session Tracker is an application for recording gaming sessions in the campus. It can keep track of the game, player, session date, start time, duration, and total points or score.

The application will let users add, view, edit, and delete gaming session records. It will also show summaries such as the most played game, the highest score, and the total playing time.

## Problem

Students may have organized gaming sessions but may not keep a clear record of the games played, players, scores, or total time spent. It can be difficult to compare results or find out which games are played the most.

This application will save gaming session records and organize the information in one place. It will help users view past sessions and see simple results based on the recorded data.

## Features

- Add a gaming session with the game title, player name, date, start time, duration, and score.
- View all saved gaming sessions.
- Edit/delete a saved session.
- Search sessions by players/game/date.
- Calculate the total gaming time.
- Find the game with the most sessions.
- Find the highest score.
- Show a simple text summary of the recorded data.

## Data

The application will save each gaming session with these details:

| Data | Example |
|---|---|
| Game Title | Mobile Legends |
| Player Name | Juan dela Cruz |
| Date | December 1, 2026 |
| Start Time | 3:30 PM |
| Duration (Minutes) | 60 minutes |
| Rounds Won | 18 |

The data will be saved so it can still be used when the application is opened again.

## Example Record

```text
Game Title: Mobile Legends
Player Name: Juan dela Cruz
Date: December 1, 2026
Start Time: 3:30 PM
Duration (Minutes): 60 minutes
Rounds Won: 18
```

## Program Flow

```text
  Start
   |
   +-- Add Session
   |      Enter details --> Check details --> Save session
   |
   +-- View Sessions
   |      Choose date or game --> Show matching sessions
   |
   +-- Edit Session
   |      Choose session --> Change details --> Save
   |
   +-- Delete Session
   |      Choose session --> Confirm --> Delete
   |
   +-- View Summary
   |      Calculate totals --> Print summary
   |
   +-- Exit
```

## Expected Output

The application should display a summary such as:

```text
GAMING SESSION SUMMARY
Total sessions: 5
Total gaming time (minutes): 270 minutes
Most played game: Mobile Legends
Highest score: 25
```

It will also show a simple bar chart of the number of rounds the user won made with text symbols:

```text
GAME SESSION COUNT (ROUNDS WON)

Mobile Legends        #### 4
Flappy bird           ##   2
Minesweeper           #    1
Chess                 ###  3
```

The bar chart can be created using loops and repeated text symbols. It will also list matching gaming sessions when users search for records.


## Task Schedule

| Task/Activity | Assigned Member(s) | Target Date | Status |
|---|---|---|---|
| Write the proposal | Sofia Rose F. Catimbang | Milestone 1 | Done |
| Make the program flow and wireframe | Sofia Rose F. Catimbang | Milestone 1 | Done |
| Create and organize gaming session data | Sofia Rose F. Catimbang | Q2 and Q3 |  |
| Build add, view, edit, and delete features | Sofia Rose F. Catimbang | Q2 and Q3 | Not set |
| Add search, filters, and summaries | Sofia Rose F. Catimbang | Q3 | Not set |
| Test and improve the application | Sofia Rose F. Catimbang | Q4 | Not set |
