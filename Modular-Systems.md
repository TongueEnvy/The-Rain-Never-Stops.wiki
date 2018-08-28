# Modular Systems

The purpose of modular systems is fairly straight forward.
Systems can be used across many games, if they are developed correctly.
Among Indie developers, this is a powerful practice.
Among giant companies, it still remains highly practical and can achieve some great effects.
"Don't Starve" versus "Oxygen Not Included".
"Breath of the Wild" versus "Super Mario Odyssey".
"Fallout: New Vegas" versus "Skyrim".
Whenever I can, I try to take that approach with this game (and any other).

## The Menu System

Essentially functions as a manager between different UI canvases.
Each canvas can be given a unique script.
Menus are able to overlap as necessary (pausing, HUD).

### Background

The menu system was initially copied from one of Unity's Tutorials.
It was useful for teaching me the UI portion of Unity.
However, I ended up gutting most of it in favor of a more light weight style.
I rewrote all the code, but follow the basic design elements.
This allowed for much greater flexibility.

## The Room System

The room system builds a queue of pre-generated rooms.
They follow a similar structural convention.

1. No platforms on the bottom layer.
2. Required platforms on the top layer.

Each room is designed with a mini challenge in mind.
The queue also controls the wave that slowly engulfs the tower.
The wave maintains a max distance of five rooms.
The queue also maintains an extra room above the player for buffering.

### Background

The room system was initially supposed to create twenty rooms between an entrance and an exit room.
Towers would have been themed differently, with new enemies and obstacles.
The wave initially was supposed to speed up the further behind it got.
I ended up figuring that a constant maximum distance made more sense (from a balancing stand point).
It's much easier to tweak as desired and removes the jarring feeling of seeing the wave change speeds.
Uncoupling the wave from room system probably isn't impossible but would require more cross object communication.
The room system has inspired other room systems for different 2D formats.