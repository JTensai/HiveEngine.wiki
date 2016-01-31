# **Requirements Document**

## Introduction

### Purpose
1.1 The purpose of this document is to establish the requirements needed to build the functionality of that engine.

### Definitions
2.1.1 A game engine is the basic software for a video game, handing content management, rendering, input, and game logic. Some engines are used only for a single game, others can be used to make any type of game. 

2.1.2 Modding a game means to edit and add existing game content in order to extend and add content to an already made game.

### System Overview and Semester Goal Functionality
3.1 The Hive Engine will be a simple data driven video game engine written in C++, designed to be highly customizable and moddable through editing XML documents, and will not require recompiling the engine source code. The engine will be a framework to build levels for a game in the third person overhead camera perspective, where the player controls their character using the WASD keys for movement, and the mouse for directing and using abilities. The player will have two abilities, one for the right and left mouse buttons. Player abilities can affect both units inside the level or the player themselves. The designer will be able to build the layout of a level and populate the level with items or enemies with customized behavior that can affect other units, or themselves. Artists will be able to build custom particle systems that support several emitters. Internally, the engine will support the entity/component structure, where every object in the game is an entity with various components that define how it looks and behaves.

## Overall Description

### Internal Interfaces

4.1.1 Data Manager: Responsible for reading XML files and creating the corresponding data structures in memory.

4.1.2 Model Manager: Responsible for managing models needed for the game in memory and distributing references to other components as needed.

4.1.3 Texture Manager: Responsible for managing texture files needed for the game in memory and distributing references to other components as needed.

4.1.4 Audio Manager: Responsible for managing audio files in memory and playing audio during gameplay.

4.1.5 Component Manager: Responsible for maintaining in memory all the components for all the entities in the game.
4.1.5.1 Transform Component: Holds the entities location, rotation, and scale in world space.
4.1.5.2 Render Component: Holds the shader used to render the entity.
4.1.5.3 Static Mesh Component: Hold a reference to the mesh for the entity.
4.1.5.4 Health Component: Responsible for tracking the health and damage done to an entity.
4.1.5.5 Movement Component: Describes the way that an entity moves.
4.1.5.6 Particle System Component: Holds and simulates the particle system emitters attached to an entity.

4.1.6 UI Manager: Handles the UI images in memory and rendering UI to the screen.

4.1.7 Input Manager: Handles all hardware input from the user.
