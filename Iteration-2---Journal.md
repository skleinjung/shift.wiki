# Iteration 2

## November 7

* abandoned 'puff' effect on death -- it looked bad, was buggy, and wasn't adding much. will focus on other features and find juice elsewhere
* Added 'item inventory action' system for items to report actions they support when in a creature's inventory

## November 8

* Basically completely removed recoil. It was freezing objects in the engine, preventing mutations. World is now stored in context, and there is a hook to retrieve it and re-render after every turn.
* Added 'modal' ui component support to expedition screen
* Added 'item interaction' system for items to report actions they support when on the ground in a creature's cell
* Implemented drop/pickup capabilities
