## Minimum Viable Product
- Cat 
- Mice 
- basic board
- coords for where the maze is for collision?
- respawn points
-timer

### Gameplay
Collisions - when cat collides with mouse, respawn, can’t go through walls

Mice has cooldown before spawn - 3-5 seconds? Scale with game duration?

for MVP - first person camera for everyone

Randomize *where* tasks are in the maze? Set a few spots where the mice/item can spawn and choose between those randomly? 3-5 random spawns are enough to keep the game interesting (Not *as* minimum, but something important to consider)
### One Task for MVP
Item from point A to point B
Cheese to mouse hole?
Taking UCSD Degree?

CAT GAMEPLAY OBJECTIVE: hunt down mice
MICE GAMEPLAY OBJECTIVE: bring item back

If you’re killed with item, should it go back to spawn or stayed there?
- Good idea: goes back to a *random* spawn?

## Implementation

### Initialization
- client 0 is cat, 1-3 are mice
- client 0 start

### Characters
On Server
  - a PlayerState struct of their location
  - Who’s currently holding an item
  - Who’s on cooldown, etc
  - Class speed, etc

On Client
- handling input, what events there are, keystrokes to accomplish those events
  - ex W is a MoveForward event
  - Clicking on the item is a pickup event
  - etc, but server actually performs/validates those actions are possible

Timer
 
## Packet Types (to Server)

### Client to Server
- Movement/Position

### Server to Client
- Move Direction/Position (includes collision with wall, teammate, any other objects)
- Captured (collision with cat)
- GameOver packet (Time over)
- TaskComplete (a teammate/you have finished a task)