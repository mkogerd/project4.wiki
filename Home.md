Welcome to the project4 wiki!

##Stage 1:
* **Critter Collection** - Create and maintain a collection (e.g., List, or Set) of Critters
* **Time Steps** - Implement worldTimeStep() in Critter.java. It should call doTimeStep() (implemented within each subclass) for each critter and resolve any critter conflicts
* **Walk function** - Invoked within each step, moves critter one position in any direction. Deducts walk_energy_cost from the invoking critter. Can't be called in same step as the run function.
* **View component** - implement public static display world method. Prints the pretty symbolic map
* **Controller Component** - I have not read into this enough

##Stage 2:
* **Offspring** - Some doTimeStep() functions will spawn offspring
* **Cull Critters** - Death is in full bloom and it's time to harvest. Remove all of the dead critters from the critter collection
* **Run function** - Invoked within each step, moves critter two position in any direction. Deducts run_energy_cost from the invoking critter. Can't be called in same step as the walk function.
* **Encounters Between Critters** - When two critters encounter the same position, an encounter takes place. This can include A.fight(B.toString()), B.fight(A.toString())... More implementation in PDF
* **Reproduce Critters** - called from doTime() or fight()
* **Algae and TestCritter subclasses

##Stage 3:
* **Movement Restrictions** - Critters cannot move twice in the same 
* **Run away from conflict** - Critters can invoke walk or run from fight() under certain circumstance laid out in the PDF
* **Three Critter Encounter** - Handle the encounters one by one in an arbitrary order
* **Rolling Dice** - Use the Critter.getRandomInt() for all of your random numbers

More stuff to be added starting on page 7 of the PDF