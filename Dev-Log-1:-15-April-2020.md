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

* **Programming Patterns:** Beyond the gameplay mechanics, this project is meant to be sort of a proof that I understand best programming practices and can implement various patterns. The turn system utilizes observer pattern, turns and grid functionality operate using singletons, and strategy pattern is the planned layout for the weapon system. More patterns may come to be implemented by the game's release. 

### Known Next Mechanics to Implement:

* Turn Timer

* Terrain Destruction Polish

* More interesting terrain with peaks and valleys

* Visual Clarity in Vertical Slice Movement (boundary lines, line renderers and/or shaders on terrain)

* Movement Limit for Grid-Based Movement

* Time Limit for Vertical Slice Movement

* More Weapons! (grenade, cluster bomb)