# Planned Features

## 1. Reimplement the menu system (COMPLETED)

### Settings Menu (Still needs work)

_Ideally, there'll be graphics, audio, and control settings in game._

## 2. Make it endless! (COMPLETED)

_Here, this is where the endless runner style gameplay will come in._
_Levels already randomly generate, but they're not endless._
_The main concern here is memory and seamless transitions._

### Room "Dictionary" (/Hash table)

_We'll reference pre-built rooms by index._
_If rooms are generated randomly, we could store a seed as our index._
_Careful though, because this could reload dead enemies, pickups, etc._

### Queue (or perhaps Deque)

_Players will progress along the queue._
_The queue will be the index of rooms._
_The flood will have a catch up mechanic so the queue can't grow forever._
_When the flood fully overtakes a room, it is unloaded from the queue._
_Perhaps when the flood is unseen, it is stored as some kind of percentage._
_At 100%, we know mathematically that the flood has overtaken a room and unload it from the queue._
_The purpose of the queue is to be able to rebuild rooms is the player falls a long ways._
_Queue only needs to be ~12 numbers long._
_10 will be for rooms past, 1 for the current room, and 1 for the next room._

### Loading Rooms

_The queue is nice, but it doesn't solve the potential problem of loading many rooms._
_I think the highest room and the room after that should always be loaded (maybe)._
_There should also (or mainly) be three rooms loaded around the player._
_These rooms are the current room, the one above, and the one below._

## 3. Multithreading this bitch.

### Basic multi threading could be:

*Room building (Mechanics)*
*Display (Girraphics)*
*BGM/SFX (Audio)*

## 4. More Obstacles/Enemies! (COMPLETED)

_Portal-esque wormholes that have a definite entrance/exit and preserve the player's momentum_
_Basic moving platforms_