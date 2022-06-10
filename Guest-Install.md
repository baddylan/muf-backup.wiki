# Installing Guest.muf (#72)
This page will tell you how to install the multi-guest.muf program.

## No-nonsense setup instructions:

1. Edit the $defines in the file, create and set the program to W and L

2. @pcreate the following players:
   - Guest
   - Guest1
   - Guest2 ...
As many guests as you want. Please note that their names do NOT have to be
guest, you SHOULD change the seek name below in the def section.

```
$def guestname "Guest"
$def guestpw1 "guest"
$def daemondbref #73
```
3. @Create an object called Guest Daemon and set the following on it:
W flag
X-Forceable flag
@flock to this program

4. Set all Guests players with the prop:
```
_connect/def:&You wake up and find yourself at {name:here}. {muf:#12345,}
```
and
```
_disconnect:&{muf:#12345,quit}
```
Where #12345 is the dbref of this program.
