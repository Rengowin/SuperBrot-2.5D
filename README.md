# SuperBrot – 2.5D Action Survival Game

SuperBrot is a 2.5D isometric action survival game developed using Unity and C# at HTW Berlin. It was created as the second project of the Game Engines course, focusing on collaborative game development.

Inspired by SUPERHOT and Vampire Survivors, the game combines time manipulation, wave-based combat, weapon progression and tactical positioning.

![SuperBrot Gameplay](GameplayScreenShots/GroupOfEnemys.png)

## Gameplay

The player controls a sentient piece of bread fighting against hostile birds in a dark world.

Time slows down almost to a standstill when the player stops moving, allowing for tactical decisions, precise aiming and dodging incoming attacks.

The goal is to survive seven increasingly challenging enemy waves and defeat the final boss.

### Core Features

- Movement-based time manipulation
- Seven enemy waves, including a final boss
- Melee enemies and explosive enemies with dash attacks
- Progressive weapon unlocks
- Player and weapon upgrades between waves
- Health, ammunition and temporary buff pickups
- Manual and automatic weapon reloading
- Custom hand-drawn 2D art, animations and tutorial illustrations

### Weapon Progression

| Progression | Weapon |
|---|---|
| Starting weapon | Pistol |
| After Wave 2 | Shotgun |
| After Wave 4 | Rocket Launcher |
| After Wave 6 | Combined Weapon |

Between weapon unlocks, players receive upgrades that improve their existing equipment and abilities.

<p align="center">
  <img src="GameplayScreenShots/UpgradeScreen.png" width="49%" alt="Upgrade selection">
  <img src="GameplayScreenShots/UnlockWeapon.png" width="49%" alt="Weapon unlock">
</p>

### Final Boss

The final wave introduces a boss encounter, challenging the player to make use of their unlocked weapons, upgrades and the time manipulation mechanic.

![Final Boss Encounter](GameplayScreenShots/BossRound.png)

### Controls

| Input | Action |
|---|---|
| WASD | Movement |
| Mouse | Aim |
| Left Mouse Button | Shoot |
| R | Manual Reload |
| Number Keys | Switch Weapon |

Weapons automatically reload when their magazine is empty.

## Technical Highlights

### Modular Weapon Architecture

The weapon system uses an inheritance-based architecture designed to support different weapon types through shared functionality.

- Abstract base classes for shared weapon behaviour
- Separation of player input, enemy input and weapon handling
- Configurable weapon statistics
- Factory-based weapon creation
- Runtime weapon unlocking
- Event-based communication with the weapon UI

This architecture allows different weapon types to reuse common functionality while implementing their own attack behaviour.

The original design also included melee weapons. Although these were not completed for the final gameplay experience, their planned integration influenced the structure and extensibility of the weapon system.

### Upgrade System

The upgrade system supports both player and weapon statistics through additive and multiplicative modifiers.

Depending on the upgrade, statistics such as damage, attack cooldown, ammunition capacity, projectile speed and weapon-specific properties can be modified during gameplay.

### Enemy Spawning and Wave Progression

Enemies are spawned through a configurable spawning system that supports multiple spawn points, different enemy types and spawn limits.

The wave system manages combat progression, rewards, weapon unlocks and the final boss encounter.

### Time Manipulation

The movement-based time manipulation system is the central gameplay mechanic. It combines global time scaling with additional adjustments to movement and gameplay behaviour.

This allows players to alternate between fast-paced combat and tactical decision-making.

## Development Challenges

One of the main challenges was integrating time manipulation with enemy behaviour, animations and combat mechanics while maintaining responsive gameplay.

Other challenges included:

- Designing systems that could be extended and integrated by multiple developers
- Combining independently developed gameplay components
- Working with inheritance-based weapon architecture
- Implementing tile-based environments
- Learning Unity's UI Toolkit
- Managing project scope within a limited development period

## Team & Contributions

### [Paul / Paulusdew](https://github.com/Paulusdew)

**Gameplay Programming & Integration**

- Implemented the core time manipulation mechanic.
- Developed player movement and enemy behaviour.
- Developed the wave progression and boss encounter.
- Extended and integrated the enemy spawning system.
- Integrated weapon unlocks, rewards and gameplay UI.
- Integrated visual and audio assets into the game.
- Contributed to level design and overall gameplay integration.

### [Andrey / selleriekraut](https://github.com/selleriekraut)

**UI Development & Audio**

- Developed the main menu using Unity UI Toolkit.
- Implemented menu animations and visual feedback.
- Developed the audio settings interface.
- Contributed music and sound effects.

### Friedrich

**2D Art & Visual Design**

- Created character and enemy sprites.
- Created environmental art and visual assets.
- Created custom tutorial illustrations.
- Contributed to the game's visual identity.

### [Benjamin Winde / RengoWin](https://github.com/RengoWin)

**Gameplay & Systems Programming**

- Designed and implemented the initial enemy spawning system, including configurable enemy data, spawn limits, multiple spawn points and basic enemy movement.
- Designed and implemented the core weapon architecture.
- Developed multiple ranged weapon types, including the pistol, shotgun, rocket launcher and combined weapon.
- Separated player input, enemy input and weapon handling into dedicated components.
- Implemented reusable pickups for health, ammunition and temporary player buffs.
- Designed and implemented a flexible upgrade system for player and weapon statistics using additive and multiplicative modifiers.
- Implemented the illustrated in-game tutorial sequence.

## What Went Well & Lessons Learned

Although the initial project scope was too ambitious, the team successfully implemented the central gameplay concept and a complete wave-based gameplay loop.

The time manipulation mechanic gives the game its own identity, while weapon progression and upgrades provide variety throughout a playthrough.

The project was a valuable learning experience in gameplay programming, game architecture, teamwork and iterative development.

## Personal Takeaways

<!-- Paul: Feel free to add your personal takeaways here. -->

<!-- Andrey: Feel free to add your personal takeaways here. -->

<!-- Friedrich: Feel free to add your personal takeaways here. -->

### Benjamin Winde

This was my first larger group game development project and my first experience developing a game as part of a team.

During the initial development phase, I also helped coordinate and distribute tasks within the team.

Working alongside another programmer taught me more about designing systems that could be extended, modified and integrated by other developers.

On the technical side, I gained practical experience with inheritance, modular gameplay architecture and the separation of responsibilities between different components.

The project also helped me better understand the importance of communication, integration and realistic project scope.

Looking back, I would approach parts of the weapon architecture differently today. I would make greater use of ScriptableObjects for weapon configuration and favour composition and interfaces over inheritance where appropriate. This could make the system easier to extend, maintain and balance.

## Technology

- Unity (6000.6.4f1)
- C#
- Unity UI Toolkit
- Git & GitHub

## Getting Started

### Play on Windows

[GitHub Releases](https://github.com/Rengowin/SuperBrot-2.5D/releases) — standalone Windows build (no Unity installation required).

### Run from Source

1. Clone or download this repository.
2. Open the project using Unity Hub with Unity 6000.6.4f1.
3. Open the main menu scene and enter Play Mode.

## Project Status

Completed university group project.

In December 2026, the project received a small post-development update to improve compatibility and playability:

- Updated the Unity version.
- Fixed the retry functionality after defeat.
- Added automatic weapon reloading while retaining manual reloading.

![Victory Screen](GameplayScreenShots/Victory.png)
