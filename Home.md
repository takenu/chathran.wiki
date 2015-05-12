Welcome to the Chathran wiki! Chathran is a project to create a free, open source role-playing game in C++. On this wiki, we primarily aim to provide information relevant to the development of Chathran.

## History 

Development began in February 2007 by Bas Fagginger Auer and Matthijs van Dorp. The original project was suspended in April 2015 when this repository was created, since the goal of Chathran had changed to the point where adjustment of the old codebase was no longer practical, and development moved to this project instead. The current project reuses some specific parts of the old project, but the fundamentals are new.

## Project goal

Chathran uses Lua scripting to initialize resources. This allows adding new content to Chathran without the need for any re-compilation. For this to work, we aim for Chathran to be able to accept very diverse resources. Consequently, Chathran must be able to handle a large number of parameters indicating the rules that specify how each resource interacts with the rest of the world.

Chathran will be a high-end video game with advanced graphics and a large world with abundant vegetation and a large population. From the user, it will require a dedicated gaming PC to run smoothly. The developers are expected to make any reasonable effort in order to keep Chathran highly scalable, for instance by using efficient search algorithms to reduce computational complexity.

Chathran is intended to be platform independent, and the inclusion of platform-dependent code is done very sparsely and only when it cannot be avoided. Ideally, we link to third party libraries and let them do the platform-dependent things for us..

#### Chathran as free software

Chathran is, and will remain, free in the sense of the [GNU GPL license](http://www.gnu.org/licenses/quick-guide-gplv3.html). Any third party code or library to be considered for inclusion must be [GNU GPL-compatible](http://www.gnu.org/licenses/license-list.html). Any resource to be considered for inclusion must be itself free, e.g. when it is licensed under a Creative Commons CC0 or CC-BY license. When possible, we prefer to include resources (such as 3D models and textures) that are produced using free software, as opposed to ones that are created using proprietary software.

## Current status

Chathran is still in the early stages of development, with major components missing. Current work focuses on implementing generic methods for loading environmental objects and rendering these.

Chathran is developed in parallel with the [tiny-game-engine](https://github.com/BasFaggingerAuer/tiny-game-engine), which itself is a recreation (mostly from scratch) of several parts of old Chathran that started in 2012. As long as neither Chathran nor tiny-game-engine have achieved a release version, there is no guarantee that linking to the original tiny-game-engine will work, however, the aim is to keep [the local fork](https://github.com/takenu/tiny-game-engine) in perfect sync with Chathran.

## Future directions

Chathran development will first focus on the core elements of a game, being: adequate loading of arbitrary objects to populate the world, algorithms for placing of these resources, and the development of a UI with which the player can control a character to explore the world. There is no timeline for this development. Once such a status would be achieved, we would consider moving to version numbering and working towards a game that is actually playable.