## Introduction
these are Forza Horizion 5's "If" statements and will generally deal with floating point variables.
with some exceptions that will be pointed out later, just know if there's not variable type listed it's a floating point value.

***

### Get Laps Completed by player
Compares the number of laps completed for a specific player
Range: 0 - 50

***

### Get Last Checkpoint passed
Compares the checkpoint ID of the last checkpoint passed
Range: 0-250

***

### Get Last Skill Earned
Compares the last skill earned by the player

Comparisons: Equals, Not Equal

types:
* Air
* Airborn pass
* Ant Food
* Awesome Skill Chain
* Bonus Barrel
* Barrel Roll
* Skillboard
* Burnout
* ¡POP!
* Confetti Cannon
* Speed
* Clean Start
* Clean Sweep
* Crash Landing
* Daredevil
* Wreckage
* Drafting
* Drift
* Ebisu Style
* E-Drift
* Clean Racing
* Feat of Clay
* Fruit Salad
* Give it Charge
* Goal!
* Going Postal
* Great Skill Chain
* Hard Charger
* Oh No!
* Creamed
* J-Turn
* Kangaroo
* Keep it Up
* Landscaping
* Drift Tap
* Lucky Escape
* Lumberjack
* Near Miss
* Smashing
* Pass
* Wrong Number
* Smactus
* Sodalicious
* Road Open
* Show Off
* Sideswipe
* Skill Earned
* Slingshot
* Cart Wheels
* Snowman
* Spike!
* Strike!
* Stuntman
* Making a Splash
* Taco Tuesday
* Threading the Needle
* Throwing Shade
* Trading Paint
* Basurero
* Tripple Pass
* Try!
* One-Eighty
* Two Wheels
* Ultimate Skill Chain
* Waterworks
* Howzat!
* Wreckingball

***

### Get Last Skill Grade
Compares the grade of the previous skill earned.

Types:
* Base
* Great
* Awesome
* Ultimate

***

### Get Last Smashable Type
Compares the last Smashable object that the player destroyed 

Comparisons: Equals, Not Equal

Types:
* Beach Ball
* Bowling pin
* Confetti Crate
* Football
* Football Goal
* Cactus Piñata
* Piñata
* Vollyball
* Treasure Chest
* Speed Trap Camera
* Bullseye Target
* Marker Board
* Beacon
* Community Gift

***

### Get Player's Place
Compares the current position of the player
Range: 1-12

***

### Get Player's Progress
Compares the player's progress in a point-to-point race
Range: 0-100

***

### Get Player's Rank
Compares the player's level (i have not been able to test this and is only an assumption)
Range 0-inf

***

### Get Player's Score
Compares the user defined score
Range: 0-inf

***

### Get Player's Team
Compares the player's team

Comparisons: Equals, Not Equal

Types:
* Red
* Blue

***

### Get Variable
Compares any user defined variable
Range: 0-inf

***

### Is Event Finished
Compares the "Finished" state to a defined boolean

Comparisons: Equals, Not Equal

***

### Is Event In Progress
Compares weather or not an event is in progress to a boolean

Comparisons: Equals, Not Equal

***

### Is Player Finished
Compares the finished state for a specific player against a boolean

Comparisons: Equals, Not Equal

***

### Is Player's Button Down
allows you to check if a player has pressed a button

**Important note:** all inputs are booleans and do not allow for half presses

Comparisons: Equals, Not Equal

inputs:
* Activate
* Brake
* Clutch
* Gas
* E-Brake
* Horn
* Rewind
* Shift Up
* Shift Down
* Steer Left
* Steer Right

***

### Is Player's Button Up
opposite of "Is Player's Button Down" it has the same types and comparisons

***

### Is Standard Scoring Enabled
Checks if the default scoring scheme is enabled
ie if score is determined by placement on the grid

Comparisons: Equals, Not Equal

***

### Get Last Split Time
Compares the player's last split time to a given variable
(split times are given in SSSS.mm format)