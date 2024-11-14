# Project Breakdown and Development Insights

Drone Defiance is a solo-developed FPS game created in Unreal Engine 5.3, blending advanced AI behaviour, environment design, weapon mechanics, and UI elements to deliver a high-stakes tactical experience. In this portfolio entry, I’ll dive into the technical processes, design choices, and challenges I encountered during development.

[![IMAGE ALT TEXT](http://img.youtube.com/vi/QRb8jdXyKHs/0.jpg)](https://www.youtube.com/embed/QRb8jdXyKHs "Drone Defiance - Official Gameplay Trailer")

## Project Setup and Asset Management

### Environment and Props:

I began with an empty Unreal Engine 5.3 project and curated a range of modular and industrial assets from the Unreal Engine Marketplace. The main assets included a Modular Building Set for the environment, an Industry Props Pack, and a Vehicle Variety Pack for realistic props and vehicles.
Characters and visual effects were sourced from Paragon assets on Unreal Engine’s Fab Marketplace, which provided the high-quality models and animations necessary for creating distinctive enemies and effects.

### Level Design:

Starting with a modular building asset packs default map, I arranged and customized the buildings to craft an immersive urban battleground. This modular approach allowed me to experiment with different layouts and optimize for player movement and combat flow. Strategic decal placements were added to guide players toward key locations in the level, a decision made after observing play testers who struggled with navigation.

## Character and Animation Setup

### Character Class Architecture:

I implemented a Base Character class in C++, designed to be extendable for different roles: Player, Boss, and Enemy. This class provided core functionality while preventing code duplication, as each character type could inherit and override specific properties and methods as needed.
![Screenshot 2024-11-14 101243](https://github.com/user-attachments/assets/63421808-e326-4084-923c-83761dfdff08)

### Player Movement and Controller:

I created two subclasses: a Player class with an enhanced input system for responsive, user-driven controls and an Enemy class with AI-based control. The enhanced input setup was crucial for responsive and intuitive character interactions, which I implemented using C++ for performance and flexibility.
![Screenshot 2024-11-14 102050](https://github.com/user-attachments/assets/2148709e-01cd-46ec-825c-09a0986fec13)

### Animation System:

Developing a base animation instance allowed me to track the player’s current state, such as aiming or shooting, which triggered specific animations and actions. This modular animation system, inherited by all player and NPC animation instances, streamlined character behavior adjustments across different states.
![Screenshot 2024-11-14 102009](https://github.com/user-attachments/assets/3947835d-c05a-4faf-b6ba-195c13576730)

## Weapon Mechanics

### Weapon Functionality:

I equipped the player with an M16 rifle, implementing shooting mechanics, line tracing, and a slight inaccuracy when not aiming to simulate realistic handling. All weapon properties, including max ammo, rate of fire, and visual/audio effects, were configured in the base C++ class for efficient management.

### Realism in Gameplay:

Ammo properties were based on real-world data for authenticity. Additionally, I incorporated dynamic shooting mechanics where line trace accuracy varies based on whether the player is aiming, enhancing immersion and skill-based gameplay.
![Screenshot 2024-11-14 102857](https://github.com/user-attachments/assets/ead9449f-219b-49a9-97b5-03b736688138)
![Screenshot 2024-11-14 104207](https://github.com/user-attachments/assets/4e53de44-4c2c-492c-9971-58cb45c54600)

## Drone Enemy AI

### Pawn Actor with Zone Detection:

The drone was implemented as a Pawn Actor for simplicity and to streamline its AI behavior. Using two overlapping spheres, I created an “Expansion” zone to detect the player’s proximity and an “Explosion” zone to trigger a self-destruct sequence when the player was within range.

### Patrol System:

I designed a patrol system where each Patrol Actor referenced another patrol point, allowing the drone to update its next destination dynamically. This created a natural patrol loop, enhancing the AI’s realism without manual waypoint configuration for each route.

[Drone Pawn C++ Code](https://github.com/officialyenum/BrotherhoodFPSPrototype/blob/main/Source/BrotherhoodFPS/Public/Pawn/BH_Drone.h)

## Boss AI and Behavior

### Behavior Trees and Perception System:

The boss character, an extension of the Enemy class, utilized behavior trees and Unreal’s perception system to track and respond to player actions. Perception stimuli, such as sight and sound, were registered to the AI controller, dynamically updating the boss’s awareness and reactions during combat.

### AI Controller and Blackboard Integration:

The AI controller’s possession function enabled real-time blackboard updates, ensuring the boss AI made decisions based on the player’s latest position and actions, further enriching the game’s tactical depth.
[Enemy C++ Header Code](https://github.com/officialyenum/BrotherhoodFPSPrototype/blob/main/Source/BrotherhoodFPS/Public/Character/BH_Enemy.h)
[Enemy Ai Controller C++ Code](https://github.com/officialyenum/BrotherhoodFPSPrototype/blob/main/Source/BrotherhoodFPS/Private/AI/Controller/BH_EnemyAiController.cpp)
## Combat and Item Interaction

### Combat Interface:

Combat functionality was managed through an interface in C++, allowing each character class to implement combat rules based on its unique characteristics. This flexible design facilitated distinct combat behavior for players and enemies without redundant code.

### Pickup System:

The item pickup system was designed with extensibility in mind, featuring an enumeration of pickup types, such as health and ammo. This approach allowed new item types to be easily added by simply updating the blueprint mesh and type enumeration.
## Game Mode and Objectives
### Session States and Game Mode Logic:

The game mode tracked core session states, including Warm Up, In Progress, Out Of Time, Player Won, and Player Died. Implementing these states in blueprint simplified debugging, though I plan to migrate this logic to C++ in future iterations for enhanced control.

### Quest and Progression System:

Based on player feedback, I added a quest system to track objectives like Drone Count, Boss Defeat, and Vehicle Key Acquisition. The quest system updated the UI as objectives were completed, helping players navigate their tasks and goals throughout the level.
## User Interface (UI)

### HUD and In-Game Menus:

* I developed three main UI components: 
    1. Main Menu: Enabled player navigation to the game level and provided exit functionality.
    2. Game HUD: Displayed player stats (health, stamina, ammo) dynamically linked to the Player Blueprint. Boss health and time remaining were also displayed for real-time feedback.
    3.  Pause Menu: Allowed players to resume or restart the game, with control tips displayed in a list widget for ease of access.
![Screenshot 2024-11-14 124524](https://github.com/user-attachments/assets/5c04c349-5858-4fa7-bc60-bdf7a56d6f8a)

### End Game Interface:

* The end-game UI displayed a customized message based on the player’s outcome, whether victory, time out, or death. This feature offered a polished finish to each playthrough, enhancing player satisfaction.
![Screenshot 2024-11-14 124624](https://github.com/user-attachments/assets/84190d29-44a9-40d1-8c5f-39df8d61baf2)

## Additional Mechanics and Optimization

### Mini-Map:

A mini-map system provided directional guidance and showed key points, like objectives and enemy locations. It was rendered in orthographic view to a 2D screen capture above the player, enabling easy orientation within the level.
![Screenshot 2024-11-14 124809](https://github.com/user-attachments/assets/b3cf7ae1-b795-4d8e-90ee-3fb337f9c329)

![Screenshot 2024-11-14 124952](https://github.com/user-attachments/assets/9da1cdff-9b3b-4a32-b88b-49167c1c5b09)

### Optimization Techniques:

To reduce the initial 1.7 GB build size, I consolidated widget management in a BP_HUD class, which handled all UI transitions and cleaned up excess lights. Additionally, I used a custom profile in the Unreal Project Launcher to fine-tune build settings. These optimizations successfully reduced the final game size to 800 MB without compromising quality.
![Screenshot 2024-11-14 125115](https://github.com/user-attachments/assets/70af448b-0178-4772-93f9-ed86b7629417)


### Challenges and Solutions:

* Bug with Game Mode in C++: Implementing game mode logic initially presented issues in C++, so I opted to build it in blueprint temporarily for smoother debugging. This choice enabled faster iteration during testing.
* Guidance for Players: In early playtests, players struggled to find the correct path through the level. To address this, I added wayfinding decals and a mini-map, which significantly improved player navigation and reduced frustration.


## Final Thoughts
Drone Defiance was an intensive solo project that showcased my ability to handle full-cycle game development. From asset management and level design to AI, UI, and optimization, this project involved a wide array of technical skills. Through strategic use of C++ and blueprints, I achieved a responsive, immersive gameplay experience while maintaining high performance and a compact build size.

This project sharpened my skills in system architecture, AI behavior design, and optimization. It also underscored the importance of player-centric design, particularly in making the game accessible and engaging for a wider audience.

