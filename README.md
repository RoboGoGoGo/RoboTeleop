# Awesome Robot Teleoperation and Data Collection

**Website directory:** [Browse on RoboGoGoGo](https://robogogogo.com/resource/roboteleop/).

A curated guide to teleoperation systems, demonstration interfaces, operator-input components and robot data recording tools.

**22 curated projects and resources.** Baseline source review: **2 December 2026**; MABEL teleoperation and recording sources checked **7 December 2026**.

Choose a collection mode, then a robot adapter and recording pipeline: leader/follower control, handheld demonstration, wearable/XR interaction or simulation. Hardware, tracking applications, camera/headset SDKs and datasets retain separate terms.

**Availability:** **Collection stack** provides a documented demonstration workflow for a particular setup; **Component** supplies part of one. **License unverified** identifies a public resource whose reuse terms remain unresolved.

## Contents

- [Leader/follower and robot collection systems](#leaderfollower-and-robot-collection-systems)
- [Handheld and wearable demonstration interfaces](#handheld-and-wearable-demonstration-interfaces)
- [Immersive teleoperation and interaction](#immersive-teleoperation-and-interaction)
- [Joystick, keyboard and browser components](#joystick-keyboard-and-browser-components)
- [Simulation and demonstration collection](#simulation-and-demonstration-collection)
- [Recording and inspection components](#recording-and-inspection-components)
- [Related resources with unverified licensing](#related-resources-with-unverified-licensing)
- [What a useful collection run should preserve](#what-a-useful-collection-run-should-preserve)
- [Related directories](#related-directories)
- [Contributing and review](#contributing-and-review)
- [License](#license)

## Leader/follower and robot collection systems

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [ALOHA](https://github.com/tonyzhaozh/aloha) | Bimanual leader/follower teleoperation and demonstration collection. | **Collection stack** · [MIT code](https://github.com/tonyzhaozh/aloha/blob/main/LICENSE); requires the documented leader/follower hardware. |
| [Mobile ALOHA](https://github.com/MarkFzp/mobile-aloha) | Mobile bimanual teleoperation and collection implementation. | **Collection stack** · [MIT code](https://github.com/MarkFzp/mobile-aloha/blob/main/LICENSE); integrates arm and mobile-base inputs. |
| [GELLO](https://github.com/wuphilipp/gello_software) | Leader-arm teleoperation software with robot adapters and logging workflows. | **Collection stack** · [mechanical parts](https://github.com/wuphilipp/gello_mechanical). [MIT software](https://github.com/wuphilipp/gello_software/blob/main/LICENSE); robot adapters/configuration are required. |
| [LeRobot](https://github.com/huggingface/lerobot) | Robot/teleoperator integrations, calibration, episode recording and dataset tooling. | **Collection stack** · [Apache-2.0 source with additional notices](https://github.com/huggingface/lerobot/blob/main/LICENSE); supported robot/teleoperator combinations have distinct dependencies. |

## Handheld and wearable demonstration interfaces

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [Universal Manipulation Interface](https://github.com/real-stanford/universal_manipulation_interface) | Handheld gripper collection with tracking, data processing and robot deployment workflows. | **Collection stack** · [hardware guide](https://docs.google.com/document/d/1TPYwV9sNVPAi0ZlAupDMkXZ4CA1hsZx7YDMSmcEy6EU/edit). [MIT code](https://github.com/real-stanford/universal_manipulation_interface/blob/main/LICENSE); tracking/processing converts handheld recordings into training data. |
| [DexUMI](https://github.com/real-stanford/DexUMI) | Wearable dexterous-hand demonstration interface, retargeting and data-processing tools. | **Collection stack** · [hardware](https://dex-umi.github.io/tutorial/hardware.html) · [deployment](https://dex-umi.github.io/tutorial/deployment.html). [MIT code](https://github.com/real-stanford/DexUMI/blob/main/LICENSE); hand/tracking dependencies are separate. |

## Immersive teleoperation and interaction

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [MABEL teleoperation](https://github.com/robotmabel/open_mabel) | Vision Pro whole-body teleoperation for mobile bimanual control, with a gateway, episode recording and LeRobot curation workflow. | **Collection stack** · [teleoperation guide](https://robotmabel.github.io/website/teleop.html) · [Apache-2.0 software](https://github.com/robotmabel/open_mabel/blob/main/LICENSE). HDF5 recording is distinct from processed training exports; Apple headset/SDK requirements and robot hardware terms are separate. |
| [Open-TeleVision](https://github.com/OpenTeleVision/TeleVision) | Immersive teleoperation with head/hand tracking and visual feedback. | **Collection stack** · [Apache-2.0 code](https://github.com/OpenTeleVision/TeleVision/blob/main/LICENSE); headset, camera SDK and robot dependencies are separate. |
| [Unitree XR teleoperation](https://github.com/unitreerobotics/xr_teleoperate) | XR-driven teleoperation, visual feedback and recording for documented Unitree robot setups. | **Collection stack** · [Apache-2.0 code](https://github.com/unitreerobotics/xr_teleoperate/blob/main/LICENSE); use supported robot/SDK/input combinations; hardware remains separately licensed. |
| [Vuer](https://github.com/vuer-ai/vuer) | Browser/XR interaction and visualization framework for spatial applications. | **Component** · [MIT code](https://github.com/vuer-ai/vuer/blob/main/LICENSE); add robot control, retargeting and recording. |
| [Dex Retargeting](https://github.com/dexsuite/dex-retargeting) | Human-hand to robot-hand kinematic retargeting components. | **Component** · [MIT code](https://github.com/dexsuite/dex-retargeting/blob/main/LICENSE); requires robot-hand models and joint limits. |

## Joystick, keyboard and browser components

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [teleop_twist_joy](https://github.com/ros2/teleop_twist_joy) | Converts ROS joystick messages into configured robot velocity commands. | **Component** · [BSD license](https://github.com/ros2/teleop_twist_joy/blob/rolling/LICENSE.txt); converts joystick messages to velocity commands. |
| [teleop_twist_keyboard](https://github.com/ros2/teleop_twist_keyboard) | Keyboard input for Twist-based ROS robot control. | **Component** · [BSD license](https://github.com/ros2/teleop_twist_keyboard/blob/rolling/LICENSE); match the ROS branch and command type. |
| [rosbridge_suite](https://github.com/RobotWebTools/rosbridge_suite) | Bridge between ROS and external applications, including browser interfaces. | **Component** · [BSD-3-Clause code](https://github.com/RobotWebTools/rosbridge_suite/blob/master/LICENSE); add an operator UI and robot-control logic. |
| [roslibjs](https://github.com/RobotWebTools/roslibjs) | JavaScript ROS client library for web-based interaction. | **Component** · [BSD license](https://github.com/RobotWebTools/roslibjs/blob/master/LICENSE); requires a compatible ROS bridge. |

## Simulation and demonstration collection

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [robosuite](https://github.com/ARISE-Initiative/robosuite) | Native manipulation environments with human-input and demonstration-collection tools. | **Collection stack** · [MIT code](https://github.com/ARISE-Initiative/robosuite/blob/master/LICENSE); actions depend on robot, device and control mode. |
| [ManiSkill](https://github.com/haosulab/ManiSkill) | Simulation task tooling with teleoperation and demonstration collection routes. | **Collection stack** · [Apache-2.0 code](https://github.com/haosulab/ManiSkill/blob/main/LICENSE); task assets include separate noncommercial terms. |
| [Isaac Lab](https://github.com/isaac-sim/IsaacLab) | Simulation learning framework with teleoperation devices and demonstration workflows. | **Collection stack** · [BSD-3-Clause core](https://github.com/isaac-sim/IsaacLab/blob/main/LICENSE); device/backend support and simulator/asset terms vary. |

## Recording and inspection components

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [rosbag2](https://github.com/ros2/rosbag2) | Timestamped ROS 2 message recording and replay. | **Component** · [Apache-2.0 code](https://github.com/ros2/rosbag2/blob/rolling/LICENSE); raw logs need alignment and episode conversion for learning. |
| [MCAP](https://github.com/foxglove/mcap) | Log format and libraries for timestamped multimodal messages. | **Component** · [MIT code](https://github.com/foxglove/mcap/blob/main/LICENSE); timestamped log container rather than a training schema. |
| [Rerun](https://github.com/rerun-io/rerun) | Multimodal logging and visual inspection of live/recorded robot data. | **Component** · [MIT](https://github.com/rerun-io/rerun/blob/main/LICENSE-MIT) or [Apache-2.0](https://github.com/rerun-io/rerun/blob/main/LICENSE-APACHE); visualization/logging, with application-specific dataset conversion. |

## Related resources with unverified licensing

This public platform guide remains useful for discovery; confirm code reuse terms with the publisher before treating it as an open-source dependency.

| Project | What it provides | Available artifacts and terms |
|---|---|---|
| [DROID robot platform](https://github.com/droid-dataset/droid) | Documented physical platform and software for teleoperated manipulation data collection. | **License unverified** · [platform setup](https://droid-dataset.github.io/droid/). No standalone repository license was located; confirm code reuse terms upstream. |

## What a useful collection run should preserve

| Record | Why it matters |
|---|---|
| Robot/device identity and calibration | Joint order, zero offsets, limits, tool geometry and camera extrinsics define the interface. |
| Observation and action schemas | Preserve units, frames, dimensions, normalization and whether actions are joint, Cartesian, absolute or relative. |
| Time and command provenance | Sensor timestamps, issued commands, measured robot state and control frequency reveal latency and alignment problems. |
| Episode boundaries and outcomes | Task instruction, reset/start/end conditions, success/failure and operator interventions make runs interpretable. |
| Raw recordings and conversion lineage | Keep raw logs and the exact conversion configuration so processed episodes can be regenerated. |
| Version and access information | Record code/config revisions and the licenses/consent conditions governing collected or redistributed data. |

A ROS bag or MCAP file is a container of messages. A training dataset additionally needs aligned observations and actions, episode semantics and task/robot metadata. RoboData indexes dataset formats and public data resources; this directory focuses on producing and inspecting new experience.

## Related directories

[RoboLabs](https://github.com/RoboGoGoGo/RoboLabs) (research labs and startups) · [RoboData](https://github.com/RoboGoGoGo/RoboData) (datasets and formats) · [RoboSim](https://github.com/RoboGoGoGo/RoboSim) (simulation environments) · [RoboBench](https://github.com/RoboGoGoGo/RoboBench) (benchmarks and tasks) · [RoboModels](https://github.com/RoboGoGoGo/RoboModels) (models and policies) · [RoboHardware](https://github.com/RoboGoGoGo/RoboHardware) (hardware designs) · [RoboTools](https://github.com/RoboGoGoGo/RoboTools) (software tools)

## Contributing and review

Suggest additions or corrections through an issue or pull request. Include the official source, available artifacts, upstream license/access conditions and the most specific category. Keep entries in this root README; projects across open-source license families are welcome. Label restrictions on separate weights, designs, data, assets or dependencies.

The review date records source inspection. Entries are discovery resources, not rankings or reproduced results. Check the selected upstream release and its notices before use.

## License

The original directory text is available under the [MIT license](LICENSE). Listed projects, model weights, hardware designs, datasets and other artifacts retain their own licenses.
