# Types of Triggers
### Checkpoint Passed
Triggers per player whenever the triggering player passes a checkpoint

***

### Collision With Environment
Trigger when a player collides with any static object
Ex:
* Large Trees
* Rocks
* Barriers
* Buildings

***

### Collision With Player
Triggers when a player collides with another player

***

### Collision With Smashable
Triggers when a player collides with an object with the "smashable" tag
Ex:
* Billboards
* Rock Walls
* Guard Rails
* Cactus

***

### Continuous
Triggers every .01 of a second for specific players

***

### Continuous (Per Player)
Triggers every .01 of a second for all players

***

### Event Start
Triggers when any race starts for a specific player

**Important note** : there is no per-player/all players version of this

***

### Jump Landed
Triggers whenever a player lands any amount of "air time"

***

### Overtake
Triggers whenever the local player overtakes any other car

***

### Scoreboard Changed
Triggers whenever the scoreboard has a change
Ex:
1'st place was overtaken by 2'nd
or
user defined score is changed

***

### Skill Chain Completed
triggers whenever the player's skill chin is banked

***

### Skill Earned
Triggers whenever any skill is earned
Ex:
* Airtime
* Drift
* Slingshot
* Ultimate Speed

***

### Vehicle Reset
Triggers whenever the player's vehicle is reset
Ex:
* checkpoint missed timer
* player's vehicle is rolled