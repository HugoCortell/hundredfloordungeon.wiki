# Welcome
Welcome to modding 101, here is a list of examples on how to mod the code.
---

### Adding names & classes
To add a custom name, find `quick_names` and insert your new name into the array.  
[Example: `, "Ester" `], make sure it is within the `{ }` and it properly follows the commas.

To add a new class, just do the exact same thing but with `quick_class`.

### Adding weapons
First go to `weapon_list` and add your new weapon [Example: `, "SuperSword" `] **at the end of the array.**  
Then go to `damage_dat` and insert the minimum and maximum damage [Example: `, "5", "15" `] **behind the "999" value!**  
_Always keep the "999" value at the end of the array or the code will overflow and crash._

### Modify starting potions, scrolls and floor count  
To modify your starting potions and scrolls go to `scrollCount` & `potionCount` respectively and change the value to   whatever you want. [Example: `int potionCount = 150;`]

To modify your starting level (floor) go to `int floor` and replace its value with anything you want.

### Modify random events
It works very similar to potions, take any of the following random events:  
`int escapeDamage = rand.Next(1, 26);  
int ranheal = rand.Next(25, 51);  
int scrolldmg = rand.Next(1, 451);`  
and change the starting and end values to whatever pleases you most.  
**_Do NOT touch `lootroll` unless you know what you are doing!_**

### Add new monsters
Same thing as weapons, but with one small difference.  
`entity_list` Hosts the monster's name.  
`entity_health` Hosts the monster's health. _This is a **static**, add only one value per monster._  
`entity_damage` Exact same thing as with weapon damage.

### Add flavor text
The very exact same thing as with player names.  
You can use it with the following: `deathnote attackPatternStr enemy_attackPatternStr` and all of the `scroll_` stuff.

### Wanna do more?
Thats about all that can be modified without breaking the code.  
If you wanna do more, you will have to heavily modify the code.  
_Go ahead, its open source for a reason!_