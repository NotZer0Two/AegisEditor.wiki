Welcome to the AegisEditor wiki, this project is not affiliated nor with MonolithSoft or Nintendo!<br>
Read the ReadME to learn how to install it

## Core Concepts
AegisEditor helps you create schematics in Unity and put them into the game using client-sided objects without having to write network code. You create the scene in the editor using lights, basic shapes and other items that can be spawned then package it and the plugin takes care of showing it on players screens. Most of the cost of running big servers with schematic is both spawning and updating, by introducing a client sided object and just small records for the server to update cuts down the usage of the server by alot with increases in TPS. The entire core idea of the project is to make Map Editing easy but optimized if possible while giving the user and map devs alot of freedom on what they can do making them the main Writers of their own scenes.

<img width="1360" height="740" alt="client_side_schematic_flow" src="https://github.com/user-attachments/assets/9a274f52-1cb0-414c-8ce8-3b06ddb53cfd" />