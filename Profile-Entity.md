# Profile Entity
Functions of the Profile Entity.
* [getHabbo()](#getHabbo)
* [getFriends()](#getFriends)
* [getGroups()](#getGroups)
* [getRooms()](#getRooms)
* [getBadges()](#getBadges)
* [getCounts()](#getCounts)

***
# getHabbo()
returns a `Habbo Entity`

All function of an [Habbo Entity](https://github.com/gerbenjacobs/HabboAPI/wiki/Habbo-Entity) can be used like this example:
```
$habboParser = new HabboParser('com');
$habboApi    = new HabboAPI($habboParser);
$myProfile   = $habboApi->getProfile('hhus-c94c3034a5aff77c13ca1ddb9145d095');

$selectedBadges = $myProfile->getHabbo()->getSelectedBadges();
var_dump($selectedBadges);
```
This will return the selected badges from this Habbo.
# getFriends()
returns a `array` with all the friends of this Habbo.
# getGroups()
returns a `array` with all the groups of this Habbo.
# getRooms()
returns a `array` with all the rooms of this Habbo.
# getBadges()
returns a `array` with all the badges of this Habbo.
# getCounts()
returns a `array` with all the amounts of friends, groups, rooms and badges  of this Habbo.