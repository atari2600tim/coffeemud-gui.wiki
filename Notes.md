Sample GMCP data

This is data sent by the game by default.  I didn't type any commands to enable it or add anything to my supports list aside from what Mudlet already has in the list.

In starting room, using Mudlet, I typed: `lua gmcp.room` which gave me
```{
  info = {
    coord = {
      cont = 0,
      id = 0,
      x = -1,
      y = -1
    },
    desc = "This is the entrance to the Mud School Zone.  Go north to go through mud school.  Go 
south to fight in the school arena.\r\n\r\nA sign warns `You may not pass these doors once you have 
passed level 5.`",
    details = "",
    exits = {
      N = 299884817,
      S = 299884783
    },
    id = "Mud School#3700",
    name = "Entrance to Mud School",
    num = 299884655,
    terrain = "wooden",
    zone = "Mud School"
  }
}
and then 1 north of that
  id = "Mud School#3757",
  name = "A Room in Mud School",
  num = 299884817,
```

* `info.coord.x` and `.y`: neighboring rooms are also -1,-1, this is not like northwest of 0,0   I assume this is a default meaning the creator did not set coordinates.  TODO: check if this is set to anything else in rooms beyond the newbie area, or on the stock CoffeeMud, or just look up help files and see if they have the ability to set this.  Might the game have something where these coordinates only apply when you're inside of a grid type of area sailing or something?  Nope.  Turns out that it is just hard-coded placeholder value according to https://github.com/bozimmerman/CoffeeMud/blob/master/com/planet_ink/coffee_mud/Libraries/CMProtocols.java#L2351 although, I have seen screenshots of the Grinder editor which shows rooms in relation to each other, so I think internally at least there are some coordinates, not sure if they would want to throw that into GMCP though.
* `info.coord.cont = 0` - continent? if so then is zero unset or is it the first in a list indexed at zero?
* `info.coord.id = 0` -- ???
* `info.id = "Mud School#3700"` is this just the room number within the zone? Will it always match zone? Is 3700 unique game-wide or zone-wide? Neighboring rooms appear to be 37xx
* `info.num` I assume this is unique game-wide just based on the size, the newbie area rooms seem to similar numbers.  However 3700 and 3757 are not 57 apart
* `info.zone` is "Mud School", maybe that matches the cont or id?

```and some id/num samples:
You are in Mud School#3701, 299884656
You are in Mud School#3702, 299884657
You are in Mud School#3703, 299884658
You are in Mud School#3704, 299884659
You are in Mud School#3705, 299884660
You are in Mud School#3709, 299884664
You are in Mud School#3711, 299884687
You are in Mud School#3712, 299884688
You are in Mud School#3713, 299884689
You are in Mud School#3714, 299884690
You are in Mud School#3715, 299884691
You are in Mud School#3716, 299884692
You are in Mud School#3717, 299884693
You are in Mud School#3718, 299884694 - shop
You are in Mud School#3719, 299884695
You are in Mud School#3720, 299884717
You are in Mud School#3757, 299884817
You are in Mud School#3758, 299884818
You are in Mud School#3759, 299884819
You are in Mud School#3761, 299884842
You are in Mud School#3762, 299884843
You are in Mud School#3765, 299884846
You are in Mud School#3766, 299884847
You are in Mud School#3767, 299884848
You are in Mud School#3768, 299884849
You are in Mud School#3768, 299884849
```
It looks like the big number increases as the little one does.  A few places it jumps.  It's probably a list of all objects, like some shop items got created shortly after creating the shop.
I believe they use diku style vnums for objects in handcrafted data files and then those are imported into the database with the other number.

My own copy looks like this in the start room:
```
  room = {
    info = {
      coord = {
        cont = 0,
        id = 0,
        x = -1,
        y = -1
      },
      desc = "Brand new database room! You need to change this text with the MODIFY ROOM command.  
If your character is not an Archon, pick up the book you see here and read it immediately!",
      details = "",
      exits = {},
      id = "START",
      name = "New Room",
      num = 79219778,
      terrain = "city",
      zone = "New Area"
    }
  }
```