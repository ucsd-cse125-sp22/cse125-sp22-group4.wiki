## Basic classes
### Characters
- Cat class
- Mice class
  - (Separate mouse classes: have them modular as some powerup rather than built too heavily in the Mice class)?
- stats (speed)

### GameBoard class
- coords for where the maze is for collision?
- respawn points

### Timer
- keep track of game time

## Gameplay objectives (focus after these basics^)
### Mice tasks
- bring item back to some goal?
- 2+ mice standing on button? 

## Packet Types (to Server)

### Client to Server
- Movement/Position

### Server to Client
- Move Direction/Position (includes collision with wall, teammate, any other objects)
- Captured (collision with cat)
- GameOver packet (Time over)
- TaskComplete (a teammate/you have finished a task)