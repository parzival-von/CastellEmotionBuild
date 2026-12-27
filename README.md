# CastellEmotion VR

A virtual reality prototype that helps *castellers* (members of Catalan human tower teams) train emotional self-regulation under pressure. It combines a noisy performance-day scene, guided breathing and real-time posture feedback from a Wii Balance Board.

Master's thesis project, Universitat Politècnica de València (2024–2025), by Asier Martínez Corona.

**[Watch the gameplay](https://vimeo.com/1102987972)** · **[Watch the promo video](https://vimeo.com/1102987995)** · **[Portfolio](https://asiercorona.es)**

## What it does

- **Explore your limits: noise.** The user stands in a town square and keeps their balance while layers of crowd and music sound build up.
- **Posture feedback.** A Wii Balance Board sends weight distribution to Unity, which shows the user's centre of pressure in real time.
- **Step-off detection.** Stepping off the board triggers a fall sound, a fade to black and a reset to the starting position.
- **Relaxation mode.** An animated breathing guide with calming phrases.
- **Training room.** The user can view three tower structures: *pilar*, *torre de dos* and *tres*.
- **Profile.** Team, nickname and usual position are saved between sessions. The chosen team changes the shirt colour of every character.

## Built with

- Unity 2022.3.62f3 (URP) and C#
- XR Interaction Toolkit 3.1.2, OpenXR and Oculus XR Plugin
- Meta Quest
- Wii Balance Board, through WiiBalanceWalker and vJoy
- Unity Input System
- Cesium for Unity (experimental scene, not included in the build)

## Where to look in the code

| Path | Contents |
| --- | --- |
| `Assets/Scripts/BalanceBoard` | Sensor reading, two-point calibration, step-off detection and feedback |
| `Assets/Scripts/CoPVisualizer.cs` | Centre of pressure display |
| `Assets/Scripts/RelaxacioUIController.cs` | Relaxation mode |
| `Assets/Scripts/CollaSelector.cs` | Team and user profile |
| `Assets/Scenes` | `MainMenu`, `Soroll` (noise) and `Train` |

## Running it

1. Clone the repository and open it with Unity 2022.3.62f3.
2. Open `Assets/Scenes/MainMenu.unity` and press Play with a headset connected to the PC.
3. To use the Balance Board, pair it with a Windows PC over Bluetooth, then use WiiBalanceWalker to send its data to a vJoy virtual joystick.

The experimental `Explore` scene needs your own Cesium ion token.

## Status

Working prototype. Two people from the *casteller* community gave informal, positive feedback. Formal testing with teams has not been done yet.

Possible next steps are formal user testing, biometric sensors and voice commands.

## Contact

Asier Martínez Corona · [asiercorona.es](https://asiercorona.es) · [LinkedIn](https://www.linkedin.com/in/asiermartinezc)
