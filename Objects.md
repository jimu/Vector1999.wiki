### user

* uid
* name [cosmetic]
* email
* avatar image [cosmetic]
* creation timestamp
* last logon timestamp

### player

* pid
* uid
* name
* tech laser
* tech maneuver

### Ship

* sid
* name [cosmetic]
* owner: pid
* status: ok, destroyed
* class: (6,9,12)
* maneuver hits:
* maneuver hits max (calc)
* warp hits:
* warp hits max (calc)
* power hits:
* power hits max (calc)
* numPods (calc)
* pod[]: {laser,cabin,cargo,destroyed,...}
* pod destroyed: bool
* velocity: vector
* acceleration: (calc from tech)
* maneuver tech (expansion rule)
* laser tech (expansion rule)

### game

* gid
* tid
* created
* last turn timestamp
* next turn deadline
* state: init, running, draw, won
* ships[]
* players[]
