# Matrix – 3D First-Person Shooter in C# (Unity)

Bachelor's thesis project in Computer Science at the "George Emil Palade" University of Medicine, Pharmacy, Science and Technology of Târgu Mureș (2024).

Matrix is a 3D first-person shooter written in **C#** with the **Unity** engine. The player goes through three levels: target practice, a level with enemies that patrol and attack, and a final boss fight. The boss's behavior is driven by a **reusable finite state machine** implemented for this project.

## Features

- **First-person controls:** walking, sprinting, jumping, mouse look
- **Weapon system:** shooting with fire rate and bullet spread, ammo counter, reloading, scope/aim, switching between weapons
- **Enemy AI:** enemies patrol random points, chase the player when they see them and attack within range, using Unity's NavMesh for pathfinding
- **Boss AI:** a state-machine-driven boss that runs to cover, then shoots, reloads and waits in a loop
- **Game flow:** main menu, level selection, pause menu, graphics and audio volume settings, health bar, game-over and victory screens

## Architecture: the state machine

The boss AI is built on a small, general-purpose state machine (`Assets/Scripts/StateMachine`), kept separate from the game logic so it can be reused for any character.

- **`StatesInterface`**: the contract every state implements: `OnEnter()`, `Tick()`, `OnExit()`.
- **`MachineState`**: holds the current state and a transition table (`Dictionary<Type, List<Transition>>`). Each transition is a target state plus a condition (`Func<bool>`). On every `Tick()`, the machine checks the conditions, switches state if one is true, and then updates the current state.
- **"Any" transitions** can fire from every state, for example to react to an event no matter what the character is doing.
- **Nested state machines:** a state can contain its own state machine. The boss's `Cover` state runs an inner machine that cycles through `Shooting → Reload → Delay → Shooting`.

Defining a behavior is short and readable:

```csharp
var runToCover    = new BossState_RunToCover(bossReferences, coverArea);
var delayAfterRun = new BossState_Delay(1f);
var cover         = new BossState_Cover(bossReferences);

At(runToCover,    delayAfterRun, () => runToCover.HasArrivedAtDestination());
At(delayAfterRun, cover,         () => delayAfterRun.IsDone());

stateMachine.SetState(runToCover);
```

The current state is also shown as a colored gizmo in the Unity editor, which makes the AI easy to debug.

## Project structure

```
Assets/Scripts/
├── StateMachine/     # Generic state machine (MachineState, StatesInterface)
├── BossScripts/      # Boss controller, boss states, shooting, health bar
├── EnemyScripts/     # Patrol / chase / attack enemy AI, projectiles
├── PlayerScripts/    # Movement, camera, health and score
├── Shooting Scripts/ # Gun, scope, targets, weapon switching
├── Enviorement/      # Cover points, level end trigger
├── UIScripts/        # Main menu, pause, level selector, graphics settings, game over
└── AudioScripts/     # Music and volume control
```

## Levels

| Scene | Description |
|---|---|
| `MainMenuScene` | Main menu, options and level selection |
| `StaticTargetScene` | Target practice with static targets |
| `MovingEnemyScene` | Enemies that patrol, chase and shoot at the player |
| `BossFightScene` | Final fight against the state-machine-driven boss |
| `DeadScene` / `CongratsScene` | Game over and victory screens |

## Controls

| Action | Input |
|---|---|
| Move | W A S D |
| Look | Mouse |
| Sprint | Left Shift |
| Jump | Space |
| Shoot | Left mouse button |
| Aim / scope | Right mouse button |
| Reload | R |
| Switch weapon | Mouse wheel or 1 / 2 |
| Pause | Esc |

## Running the project

1. Install **Unity 2022.3.21f1 (LTS)** through Unity Hub.
2. Clone the repository:
   ```
   git clone https://github.com/RaulDan2001/Matrix.git
   ```
3. In Unity Hub, click **Add → Add project from disk** and select the cloned folder.
4. Open `Assets/Scenes/MainMenuScene.unity` and press **Play**.

## Technologies

C# · Unity 2022.3 LTS · Unity AI Navigation (NavMesh) · ProBuilder · TextMesh Pro · Unity UI · Git / GitHub

## Credits

- The gameplay code in `Assets/Scripts` was written for this project.
- NavMesh building components and examples: Unity Technologies (MIT license; the `LICENSE` file in this repository belongs to these components).
- 3D models, effects and UI samples come from Unity Asset Store packages: Sci-Fi Styled Modular Pack, Sci Fi Gun Light, Sci-fi Pistol, Sci-Fi Warrior PBR HP Polyart, Sci-fi Drones, WarFX (JMO Assets) and Unity UI Samples. They belong to their respective authors.
