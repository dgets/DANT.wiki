# Timer Class Layout
This contains all of the information in the running or paused timers in DANT.

## Properties
* **name** -- _string_ of self-explanatory nature
* **tmpTarget** -- _DateTime_ containing when the timer will sound; **NOTE**: this needs to be recalculated after any pause, obviously.  I believe this was a bug hangup point before
* **interval** -- _TimeSpan_ containing the amount of time left to count down
* **soundbite** -- _string_ containing the filespec of the media file to play upon countdown completion, or a value (again, perhaps _null_?) to signify a console beep, instead
* **running** -- _Boolean_ containing whether or not the timer is currently active and running

## Methods
* `setInterval()` -- sets the interval based on the current time, and the _tmpTarget_ value (tricky switching of methods between this and _interval_ based on pause/running status)
* `checkIfFiring()` -- checks whether or not the timer has hit 0
* `returnCountdown()` -- returns the displayable _string_ value for display of time remaining in the timer