**Summary**

Encounter friendly boats along the shore that agree to join you.

**Where?**

Along the shore.

**When?**

Whenever, randomly - possibly in the beginning it should be forced to be the first encounter you see.

**Why?**

So that the player can acquire additional boats and people for the journey, or possibly make the tough choice that their floatilla is already too large to take on more people (particularly if the people have low stats: if this happens, including what becomes of the people they left behind should be in the epilogue too)

**What happens during the encounter?**

* See a boat in the distance
* Once you get within a certain distance of the boat, press INTERACT button to start dialog
* Dialog pops up with captain/crew of the boat, asking to join
		○ See stats of people and boat

**What happens after the encounter?**

* Choose to join: open the boat management to assign the boat to a location, and people management to assign the people. 
* Choose to leave behind: some sob story dialog about telling them no

**Friendly Ship Design Details**

Friendly ships come in all shapes and sizes!  Literally!

Ship hulls align to a square grid, which makes it easier/possible to create the floatilla concept and the snapping UI.  

My current plan is that ships:

* Will have their hulls randomly formed from sizes between 2x1 and 5x5 (I'll pick ones that feel good, and they'll get pulled from like tetris pieces)
* When a ship is generated:
  * Between 1-4 "mooring points" will be placed on outward-facing pieces of hull
    * Each ship design will have a set # of mooring points, but where they are placed will be random - OR NOT!  Maybe for v1 they are fixed in known spots.
  * Some number of engines and cannons
    * Count number of external-facing faces
    * Subtract # of mooring points chosen
    * Determine some % of it covered by devices
    * Randomly choose placement on remaining faces, and whether engine or cannon
    * ALTERNATIVE: For v1, these could also be fixed
  * Could similarly have different cannon configurations - fast and low power, slow recharge and high power

Ships for v1 will likely just be idle, but might need some basic AI if I make the "Friendly ship under attack" encounter

