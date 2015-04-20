If you import the FM-Jar-File to your own plugin, here's what you can use then.
(Obviously, there are barely functions to use, but I'm about to change that)

## `double getSpeedMultiplier()`
**Location:** FasterMinecarts.java

**Function:** This function returns you the current speedmultiplier as a **double**, which is given in the config of FM.

## `void setMultiplier(String multiplier)`
**Location:** FasterMinecarts.java

**Function:** Changes the speed multiplier in the config of FM.

## `void changeAllMinecarts(Player player)`
**Location:** FasterMinecarts.java

**Function:** Changes speed of all minecarts in the world of the Player `player` to the given one in the config of FM.