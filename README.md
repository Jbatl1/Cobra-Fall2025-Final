# Nexus: Escape RPG

## Project Overview

**Nexus: Escape** is a text-based science-fiction adventure RPG developed as a collaborative software development project. The story follows a player who awakens in the wreckage of a starship with no memory of their identity. As they explore a fractured galaxy, encounter enemies, solve puzzles, and uncover lost memories, they gradually discover their connection to the creation and fate of the universe.

The project focused on developing the core mechanics of an exploration-based RPG, including room exploration, inventory management, puzzle interactions, and turn-based combat.

## Successfully Implemented Features

According to the team's final project presentation, the following features were successfully implemented:

### 1. Room Exploration
- Explore rooms using the `Explore` command.
- View room descriptions and discover available items, puzzles, or monsters.
- Handle rooms that do not contain additional activities.

### 2. Puzzle Interaction
- Attempt to solve puzzles encountered during exploration.
- Examine puzzles before deciding whether to complete them.
- Skip certain puzzles and continue exploring, with a health-point penalty.

### 3. Item and Inventory Management
- Pick up items found throughout the game.
- Drop items from the player's inventory into the current room.
- Add items held by the player to their inventory.
- Access the inventory to view collected items, including consumables, weapons, artifacts, and materials.
- Store collected items for later use.
- Purchase items through a bartering system using items from the player's inventory.

### 4. Monster Encounters and Combat
- Inspect monsters to view their names, descriptions, health, and attack power.
- Engage monsters through turn-based combat.
- Reduce both player and monster health during combat exchanges.
- Use consumable items during combat for healing or protection.
- Flee from certain monster encounters, subject to combat penalties.

## Features Not Successfully Implemented

The final presentation also identified several requirements that the team was unable to complete:

- **Puzzle Hints:** Players could not request hints while attempting puzzles.
- **Story Progression Tracking:** A checklist system for tracking narrative objectives was not completed.
- **Progression Restrictions:** The game did not fully implement restrictions on movement and story progression based on completed objectives.
- **Nonlinear Story Progression:** The intended system allowing players to complete the story in different orders was not completed.
- **Dedicated User Interfaces:** Separate interfaces for navigation, narrative, room exploration, puzzles, combat, and inventory were not successfully implemented.

## Team Contributions

The final presentation documented the following team contributions. Each member's assigned classes and components were marked as completed and posted to GitHub.

| Team Member | Contributions |
|---|---|
| Caleb Butler | Player, Artifact, Consumable, Key, Material, Energy Weapon, Weapon, View, Controller, Model, Crash Site, Landing Site, Main |
| Anita Philip | Room, Map, Loot Puzzle, Puzzle, Boundary Puzzle, Database Connection, Player, Model, Main, Item |
| Kai Wiggins | Entity, Monster, Player, View, Room, Puzzle, Boundary Puzzle, Controller |
| My Tran | Landing Site, Crash Site |

## Lessons Learned

Throughout the development process, the team identified several important challenges and lessons:

- **Project Scope:** The original project included more features than the team could realistically implement within the available timeframe.
- **Requirements Documentation:** Developing and working from the Software Requirements Specification (SRS) helped establish the intended functionality and project expectations.
- **GitHub and Version Control:** The team gained experience using GitHub and the terminal to collaborate and contribute code.
- **Software Design:** The initial coding approach presented challenges, particularly when determining how to structure and implement the game's rooms.
- **Time Management:** The team had approximately two weeks to implement the planned functionality, which limited the number of features that could be completed.

## Skills and Concepts Applied

- Object-oriented programming and class-based development
- Software requirements analysis
- Game logic and feature development
- Room and map organization
- Inventory and item management
- Puzzle and combat mechanics
- Database connection implementation
- GitHub collaboration and version control
- Team-based software development

## Project Team

**Team Avengers**

- Caleb Butler
- Anita Philip
- Kai Wiggins
- My Tran

---

*This project represents a collaborative effort to design and develop a text-based RPG. The implemented features reflect the team's final project presentation; planned features that were not completed are documented separately.*
