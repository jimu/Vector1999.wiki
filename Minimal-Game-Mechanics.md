# Command Interface
###### create player
{result: ok|fail}
###### create game
{result: ok|fail}
###### get list of open games
{result: list}
###### join game gid pid
{result: ok|fail}
###### get list of games awaiting my orders
{result: list}
###### fetch game gid pid

    {result: game, name, pids, current turn, turns:
    {gid, 0, pid, playback commands, final game-state}
    {gid, tid, pid, playback commands, final game-state}

##### submit_orders {gid, pid, tid, uid, passwd, {commands}}

    {result: ok|fail, reason}

reasons include:  bad gid, bad pid, pad tid, bad uid, bad passwd, bad commands, game completed

### orders
- thrust shipid vector
- laser shipid targetid
- yield "message"
- request_draw "message"
- message [anon] recipient "message"
- wall [anon] "message"
- annotate "message"

