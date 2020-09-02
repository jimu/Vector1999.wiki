# Vector 1999 Design Document

## Summary

The board game Vector 3 with a Space 1999 theme.

First implementation of JGame/IGAP API

## Project Concept

Asynchronous turn-based strategy game. 2+ players plot moves simultaneously and submit their orders which are then processed by a server with the results returned to the game clients.

# Features

## JGAME Features

- Player Registration
- Game Message Store
- Chat
- Annotation
- Game History

## Game Module Features

- 2+ players
- Ship records

# Server Features

### IMAP/CRUD functionality

- Create player [pid]
- Create game [open, closed-by-password, closed-by-pid]
- Create turn [gid, pid, tid]

- Read player list [*]
- Read player [pid]
- Read game list [*]

- Read game [gid, *, *] 
- Read result list [gid, pid]
- Read result [gid, pid, tid]

- Read turn [Never]

### Addition Functions

- Run turn
- Send results to subscribers

### Player Representation
  - Play and Replay players could be represented in two ways:
  - promote a psudo-history feel to it.  Therefore, usernames and email address will not be a prominent part of turn reports.  It will be "The Evil Red Empire" vs. "Rebellion"
  - promote an authentic tournament representation of the match:  "User234221" vs "bobjohnson"
  - position first: "White (Fischer) vs Black (Kasparov)"
  - player first: "Fischer (white) vs Kasparov (black)
  - Allow players to name their positions: 
  - Always include position: "White vs White") White player could name himself Black
  - None of these options require user.name.   However, it's convenient to have player.name DEFAULT to user.name