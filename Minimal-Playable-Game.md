## Minimal Features
* accept and execute server commands from command line
* display board in current state
* display log, line by line
* connect log with game-chart-display and ship-status-displays [1]
* accept player burn orders
* accept player fire orders
* accept player warp orders
* display ship schematic when hovering over ship
* display charts when menu selected
* setup!

## setup commands
* purchase & position ships  
`buyship class:9, pods:[laser,laser,cargo,cargo], position:{x:3,y:3,z:0}`
* purchase technology  
`buytech {tech:laser, level:3}`

## internal commands
- next-log [>]
- next-turn [>>]
- prev-log [<]
- prev-turn [<<]
- rewind [|<]
- forward-current [>|]
- show-ship [hover over ship on display]
- thrust-command [player drags projected-ship]
- fire-command [player clicks enemy ship while friendly, armed ship selected]
- warp-command [player clicks warp button on friendly ship schematic]
- show-chart [player clicks chart menu]

### sub commands
- display ship: sid
- display pod destruction: sid, pod
- display ship damage: sid
- display ship destruction: sid
- flash ship position: sid
- display ship movement: sid, from, to
- display ship projected position: sid, from, to
- display ship fire: sid, target
- display chart: chart-id
- highlight chart row/col: chart-id, row/col
- roll die
- show chart result: chart-id, cell
- decorate warp icon
- show warp animation
