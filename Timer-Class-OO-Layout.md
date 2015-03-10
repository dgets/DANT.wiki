# Timer Class Layout
This contains all of the information in the running or paused timers in DANT.

## Properties
* **name** -- _string_ of self-explanatory nature
* **tmpTarget** -- _DateTime_ containing when the timer will sound; **NOTE**: this needs to be recalculated after any pause, obviously.  I believe this was a bug hangup point before; this has since been **removed** in lieu of:
* **origInterval** -- _TimeSpan_ containing the original (immutable) amount of time to count down from a freshly reset timer
* **interval** -- _TimeSpan_ containing the amount of time left to count down
* **soundbite** -- _string_ containing the filespec of the media file to play upon countdown completion, or a value (again, perhaps _null_?) to signify a console beep, instead
* **running** -- _Boolean_ containing whether or not the timer is currently active and running

## Methods
* `toggleRunning()` -- toggles the running status of the timer (ie on checkmark change)
* `checkIfFiring()` -- pretty self-evident, I would hope


### Getters/setters
Doing it this way just because the protection is starting to seem like a good idea with the nature of all of the bugs going on.

* `setInterval()` -- sets the interval based on _origInterval_
* `getInterval()` -- returns the current interval (this may be a timer in progress -- see _running_)
* `getOrigInterval()` -- the max duration of the timer
* `setOrigInterval()` -- change the 'permanent' countdown time setting
* `getHasRung()` -- checks whether or not the timer has hit 0
* `setHasRung()` -- sets whether or not the timer has hit 0
* `getRunning()` -- get whether or not the timer is currently running
* `setRunning()` -- set this status