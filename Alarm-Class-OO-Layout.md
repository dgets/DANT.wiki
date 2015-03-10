#Alarm Class

This object contains all of the information for stopped or running Alarms.

## Properties
* **name** -- _string_ (self-explanatory)
* **ringAt** -- _DateTime_ (ditto)
* **running** -- _Boolean_ (whether or not the alarm is active currently)
* **soundbite** -- _string_ containing the filename of the soundbite to play when the alarm activates; waiting to implement some sort of different value (_null_, perhaps?) in order to signify that there should be a console beep, instead (some terminals don't have audio, por dios)
* **interval** -- _TimeSpan_ containing how much time is left in the 'countdown' to ringing

## Methods
* `returnCountdown()` -- returns a _String_ containing the displayable formatted text of how much time is left
* `toggleRunning()` -- flips the running status
* `checkIfFiring()` -- returns based on whether or not the time has been reached

### Getters/setters
* `getInterval()`
* `setInterval()`
* `getHasRung()`
* `setHasRung()`
* `getRunning()`
* `setRunning()`

