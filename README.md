# Shadow Switch — The Last Beacon | Homework 6, Part A

[Play on itch.io](https://projectgame12.itch.io/shadow-switch-homework-6) · [Independent 3D version](https://github.com/pojectgame12/Homework6-ShadowSwitch3D)

## Concept and opening
Noor and Maya must restore light to the valley. Aim the ancient lamp at the obelisk to turn shadows into a solid bridge. Recover crystals and reach the exit while managing lamp energy and time.

The dedicated opening scene presents four seconds of story followed by action-driven instructions: move, jump, activate the lamp, aim it, and collect a crystal and cross the bridge. The player advances by performing actions rather than waiting for fixed tutorial timers. The opening is designed for the first 30 seconds of play; its duration depends on player input. [Tutorial configuration and progression](https://github.com/pojectgame12/Homework6-ShadowSwitch2D/blob/main/Assets/Scripts/Homework6/ShadowTutorial.cs#L8-L48) · [On-screen instructions](https://github.com/pojectgame12/Homework6-ShadowSwitch2D/blob/main/Assets/Scripts/Homework6/ShadowTutorial.cs#L50-L66).

## Controls
| Action | Input |
|---|---|
| Move | A/D or left/right arrows |
| Jump | Space or W |
| Toggle lamp nearby | E |
| Aim lamp | J/L or click the obelisk |

## Level selection and world building
The main menu provides direct access to the opening and all three difficulty levels, independently of campaign progression. Story Campaign is also available.

| Level | Design |
|---|---|
| Easy — First Bridge | Wide optional practice step and original shadow bridge |
| Medium — Lost Archive | Two raised platforms and an elevated second crystal |
| Hard — Grey Warden | Three narrower ascending ledges, elevated crystal and existing moving sentinel |

The new platforms use sprite renderers and BoxCollider2D; decorative beacons use ShadowMapPulse. See [menu](https://github.com/pojectgame12/Homework6-ShadowSwitch2D/blob/main/Assets/Scripts/UI/GameMenuUI.cs#L23-L40), [map layouts](https://github.com/pojectgame12/Homework6-ShadowSwitch2D/blob/main/Assets/Editor/Homework6MapInstaller.cs#L42-L64), and [geometry and animated beacons](https://github.com/pojectgame12/Homework6-ShadowSwitch2D/blob/main/Assets/Editor/Homework6MapInstaller.cs#L73-L99). EchoShift is not included in the [enabled build scenes](https://github.com/pojectgame12/Homework6-ShadowSwitch2D/blob/main/ProjectSettings/EditorBuildSettings.asset#L7-L46).

## Implementation
| Component | Responsibility and source |
|---|---|
| PlayerController | [Movement, impulse jump and ground detection](https://github.com/pojectgame12/Homework6-ShadowSwitch2D/blob/main/Assets/Scripts/Player/PlayerController.cs#L41-L89) |
| LampController | [Lamp input, alignment, energy and recharge](https://github.com/pojectgame12/Homework6-ShadowSwitch2D/blob/main/Assets/Scripts/World/LampController.cs#L79-L130) |
| ShadowBridge | [Bridge state and physical collider](https://github.com/pojectgame12/Homework6-ShadowSwitch2D/blob/main/Assets/Scripts/World/ShadowBridge.cs#L13-L37) |
| GameSession | [Level configuration, crystal collection, goal and outcome](https://github.com/pojectgame12/Homework6-ShadowSwitch2D/blob/main/Assets/Scripts/Game/GameSession.cs#L58-L119) |
| ShadowCampaignProgress | [Campaign and practice progression](https://github.com/pojectgame12/Homework6-ShadowSwitch2D/blob/main/Assets/Scripts/ShadowCampaign/ShadowCampaignProgress.cs) |
| ShadowTutorial | [Inspector-adjustable tutorial parameters](https://github.com/pojectgame12/Homework6-ShadowSwitch2D/blob/main/Assets/Scripts/Homework6/ShadowTutorial.cs#L8-L13) |

Movement speed and jump speed can be configured through level settings; tutorial timing, movement thresholds, energy and time limits are serialized. Player ground-probe and death thresholds and lamp rotation/beam settings are also serialized in the Inspector. Structural constants and authored layout/UI coordinates remain in code.

## Unit tests
Unity EditMode: **13 passed, 0 failed, 0 skipped**, according to the committed [test results](https://github.com/pojectgame12/Homework6-ShadowSwitch2D/blob/main/TestResults_20261130_230705.xml#L1-L3). Tests cover lamp alignment and energy, missing obelisk, recharge, bridge collision, campaign scene selection, session rules and tutorial progression. [Test code](https://github.com/pojectgame12/Homework6-ShadowSwitch2D/blob/main/Assets/Tests/Editor/ShadowSwitch2DTests.cs#L52-L153).

## Run locally
Open the repository as a Unity project using Unity 6000.3.25f1. Open `Assets/Scenes/MainMenu.unity` and press Play. For tests, use Window > General > Test Runner > EditMode > Run All. For a browser build, select Web in Build Profiles and keep MainMenu first.

## Verification scope
EditMode tests are not a substitute for a complete playthrough. Verify the opening runs for at least 30 seconds without errors and each level can be completed in the published browser build.

## Earlier design and implementation traceability
- [Player experience: challenge, difficulty, flow and feedback](https://github.com/pojectgame12/HomeWork4/blob/main/dramatic-elements.md#L21-L59).
- [Emotions and narrative introduction](https://github.com/pojectgame12/HomeWork4/blob/main/dramatic-elements.md#L75-L94).
- [Prior worldbuilding and world rules](https://github.com/pojectgame12/HomeWork4/blob/main/dramatic-elements.md#L147-L165).
- [Earlier gameplay boundaries, win/loss conditions and physics](https://github.com/pojectgame12/HomeWork4/blob/main/README.md#core-game-loop-and-winloss-conditions).
- [Homework 5 campaign plan and narrative progression](https://github.com/pojectgame12/HomeWork4/blob/main/README_HOMEWORK5.md#implemented-game-overview).

These are the available earlier design references; the gameplay boundaries link refers to the prior implementation documentation, not a separately verified formal boundaries design document.

## Continuous integration
The course-provided GitHub Actions C# linter is configured to run on pushes and pull requests. Check the latest commit in the Actions tab for the actual result. A successful historical unit-test run does not establish a successful lint run.
