# Dev Log 1
## 15 April 2020

Welcome to my first developer log for the "vertical slice" build of Fossil Fuel.
Here, I'll go over the mechanics I've implemented, my thought process, and my future plans for the game.

### Central Mechanics: A List

Here I've compiled a list of the mechanics which are central to Fossil Fuel, which have either been fully implemented or are important to the full release.

* **Hybrid Gameplay:** The concept for this game stemmed from brainstorming games that incorporate multiple genres. Fossil Fuel was born from the idea of grid-based TBS movement combined with _Worms_-style combat -- Essentially attempting an answer to the question, "What if Fire Emblem had a different combat system once you select your attack target?". That leads into the next few mechanics:

* **Limited Grid-Based Movement:** In order to balance the game and make rounds interesting, it felt right to consider limiting grid-based movement to a range like it's limited in most TBS games. In this way, positioning becomes important and the decision of who to attack is central to where to move your units. This also should end up making the 2D combat more interesting. Currently, grid-based movement is functional, but without a movement limit.

* **2D _Worms_-style Combat:** This has been really fun to work out so far. Combined with the grid-based movement, which is top-down, units are able to attack each other on a vertical slice of the battlefield, with terrain destruction occurring in 3D space. Players' movement is also limited to the bounds of their chosen grid space. Thus, your skill with your weapons is as deterministic of your success as your positioning, and players are able to think carefully about lining up enemy units so they can hit multiple at once.

* **Terrain Destruction:** This mechanic has been tricky, and for the vertical slice is incomplete but partially functional. Allowing weapons to destroy terrain feels important to the concept of _Worms_-style combat, so adapting that to 3D space with movement in 2D has proven a slight challenge. By release, there will be more functionality around destroying terrain. Right now, it serves as a small component of the vertical-slice movement, with player-made craters visible from the top-down view. Also important to this mechanic is a hazard at the bottom of the map which kills units instantly, following _Worms_'s example.

* **Various Weapon Choices:** This feature is not yet implemented for the vertical slice, with the only weapon available being the classic rocket launcher. Later on, weapon choice will add to the incentives for players to move wisely and cause as much damage as possible, with grenades, cluster bombs, and more planned.

* **Programming Patterns:** Beyond the gameplay mechanics, this project is meant to be sort of a proof that I understand best programming practices and can implement various patterns. The turn system utilizes observer pattern, turns and grid functionality operate using singletons, and strategy pattern is the planned layout for the weapon system. More patterns may come to be implemented by the game's release. More info about the code organization is in the following section.

### Code Organization:

Here is a class diagram illustrating the main class systems and dependencies I've built so far, with dependencies (references, etc) in the form of blue arrows:

![Class Diagram](https://i.imgur.com/KQ5RjHj.png)

As you can see, the main structure of my code aside from the weapon system is the use of central "manager" classes, TurnManager being a singleton and UnityGridManager existing in-scene in Unity, to reduce the uncertainty of dependencies. The main gameplay functionality is the responsibility of those classes which depend on TurnManager to determine their behavior. The GridManager's main functions are to build the grid and place players on it, storing relevant information for grid movement.

The weapon system utilizes strategy pattern, with weapons deriving from IWeapon and implementing their own behavior on top of the default behaviors for aiming and firing.

I also intend on building a command pattern to replace the InputHandler with, hence its separation from the rather specific movement classes. This will require a good deal of refactoring.

I had a pretty clear purpose for most of these classes when I started in on the project, but the number of dependencies is mounting. I'm always brainstorming where I can implement new patterns and practices, but I consider this a good start.

### Known Next Mechanics to Implement:

* Turn Timer

* Terrain Destruction Polish

* More interesting terrain with peaks and valleys

* Visual Clarity in Vertical Slice Movement:
   - Boundary walls
   - Line renderers and/or shaders on terrain to show the current line of terrain

* Movement Limit for Grid-Based Movement

* Time Limit for Vertical Slice Movement

* More Weapons! 
   - Grenade
   - Cluster bomb
   - Others?

* Cleaner Turn System:
   - Abstracted decorated scripts with "state", which Monobehaviour scripts have reference to
   - Active characters (the abstracted objects, NOT the GameObjects) placed in an OrderedList that the turn manager iterates through, updating the state of each object