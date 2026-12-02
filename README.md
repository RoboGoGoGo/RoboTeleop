# Awesome Robot Teleoperation and Data Collection

A curated guide to teleoperation systems, demonstration interfaces, operator-input components and robot data recording tools.

**21 curated projects and resources.** Last source review: **2 December 2026**.

Start with the collection mode: robot-connected leader/follower control, handheld demonstration, wearable/immersive interaction or simulation. Then choose the robot adapter and recording pipeline. A hand-tracking library, a browser bridge and an integrated collector provide different parts of that pipeline.

Open-source code is included across license families. Hardware, camera/headset SDKs, tracking applications, datasets and model weights can have separate conditions. Entries explicitly distinguish complete collection workflows from components.

## Contents

- [Leader follower and robot collection systems](#leader-follower-and-robot-collection-systems)
- [Handheld and wearable demonstration interfaces](#handheld-and-wearable-demonstration-interfaces)
- [Immersive teleoperation and interaction](#immersive-teleoperation-and-interaction)
- [Joystick keyboard and browser components](#joystick-keyboard-and-browser-components)
- [Simulation collection and input devices](#simulation-collection-and-input-devices)
- [Recording and inspection components](#recording-and-inspection-components)

## Leader follower and robot collection systems

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [ALOHA](https://github.com/tonyzhaozh/aloha) · [guide](https://github.com/tonyzhaozh/aloha/blob/main/README.md) | Bimanual leader/follower teleoperation and demonstration collection. | Robot-connected collection stack with an assembly guide. [MIT code](https://github.com/tonyzhaozh/aloha/blob/main/LICENSE); requires the documented robot components and calibration. |
| [Mobile ALOHA](https://github.com/MarkFzp/mobile-aloha) · [guide](https://github.com/MarkFzp/mobile-aloha/blob/main/README.md) | Mobile bimanual teleoperation and collection implementation. | Coordinates arm and mobile-base inputs in its documented setup. [MIT code](https://github.com/MarkFzp/mobile-aloha/blob/main/LICENSE); physical integration and timing matter. |
| [GELLO](https://github.com/wuphilipp/gello_software) · [guide](https://github.com/wuphilipp/gello_software/blob/main/README.md) | Leader-arm teleoperation software with robot adapters and logging workflows. | Mechanical repository supplies printable parts and assembly guidance. [MIT software](https://github.com/wuphilipp/gello_software/blob/main/LICENSE); adapt configuration and joint mappings to the target robot. |
| [LeRobot](https://github.com/huggingface/lerobot) · [guide](https://github.com/huggingface/lerobot/blob/main/README.md) | Robot/teleoperator integrations, calibration, episode recording and dataset tooling. | Supported combinations depend on robot, teleoperator and policy configuration. [Apache-2.0 source with additional notices](https://github.com/huggingface/lerobot/blob/main/LICENSE); dataset/model terms are separate. |
| [DROID robot platform](https://github.com/droid-dataset/droid) · [guide](https://github.com/droid-dataset/droid/blob/main/README.md) | Documented physical platform and software for teleoperated manipulation data collection. | Use the official hardware/setup guide and collection workflow. A standalone repository license was not located in this review; verify code reuse terms upstream. Robot components remain separately licensed products. |

## Handheld and wearable demonstration interfaces

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [Universal Manipulation Interface](https://github.com/real-stanford/universal_manipulation_interface) · [guide](https://github.com/real-stanford/universal_manipulation_interface/blob/main/README.md) | Handheld gripper collection with tracking, data processing and robot deployment workflows. | Handheld recordings require the documented calibration/processing pipeline before policy training. [MIT code](https://github.com/real-stanford/universal_manipulation_interface/blob/main/LICENSE); hardware and camera/tracking dependencies are separate. |
| [DexUMI](https://github.com/real-stanford/DexUMI) · [guide](https://github.com/real-stanford/DexUMI/blob/main/README.md) | Wearable dexterous-hand demonstration interface, retargeting and data-processing tools. | Hardware and deployment guides cover the documented hand configurations. [MIT code](https://github.com/real-stanford/DexUMI/blob/main/LICENSE); phone tracking applications and robot-hand products have separate terms. |

## Immersive teleoperation and interaction

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [Open-TeleVision](https://github.com/OpenTeleVision/TeleVision) · [guide](https://github.com/OpenTeleVision/TeleVision/blob/main/README.md) | Immersive teleoperation with head/hand tracking and visual feedback. | Includes simulation and physical-system examples. [Apache-2.0 code](https://github.com/OpenTeleVision/TeleVision/blob/main/LICENSE); headset, camera SDK and robot dependencies are separate. |
| [Unitree XR teleoperation](https://github.com/unitreerobotics/xr_teleoperate) · [guide](https://github.com/unitreerobotics/xr_teleoperate/blob/main/README.md) | XR-driven teleoperation, visual feedback and recording for documented Unitree robot setups. | Use the exact supported robot, SDK and input configuration. [Apache-2.0 code](https://github.com/unitreerobotics/xr_teleoperate/blob/main/LICENSE); public teleop software does not make the robot hardware open. |
| [Vuer](https://github.com/vuer-ai/vuer) · [guide](https://github.com/vuer-ai/vuer/blob/main/README.md) | Browser/XR interaction and visualization framework for spatial applications. | Infrastructure for building an operator interface; requires robot control, retargeting and recording integration. [MIT code](https://github.com/vuer-ai/vuer/blob/main/LICENSE). |
| [Dex Retargeting](https://github.com/dexsuite/dex-retargeting) · [guide](https://github.com/dexsuite/dex-retargeting/blob/main/README.md) | Human-hand to robot-hand kinematic retargeting components. | A retargeting library, not an entire teleoperation/collection application. [MIT code](https://github.com/dexsuite/dex-retargeting/blob/main/LICENSE); robot-specific models and limits are required. |

## Joystick keyboard and browser components

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [teleop_twist_joy](https://github.com/ros2/teleop_twist_joy) · [guide](https://github.com/ros2/teleop_twist_joy/blob/rolling/README.md) | Converts ROS joystick messages into configured robot velocity commands. | ROS 2 command component; configure scaling, enable buttons and downstream base control. [BSD license](https://github.com/ros2/teleop_twist_joy/blob/rolling/LICENSE.txt). |
| [teleop_twist_keyboard](https://github.com/ros2/teleop_twist_keyboard) · [guide](https://github.com/ros2/teleop_twist_keyboard/blob/rolling/README.md) | Keyboard input for Twist-based ROS robot control. | Match the ROS branch and command message type to the robot. [BSD license](https://github.com/ros2/teleop_twist_keyboard/blob/rolling/LICENSE); supplies commands rather than training episodes. |
| [rosbridge_suite](https://github.com/RobotWebTools/rosbridge_suite) · [guide](https://github.com/RobotWebTools/rosbridge_suite/blob/master/README.md) | Bridge between ROS and external applications, including browser interfaces. | Transport/server components; an operator UI and robot-control logic must be supplied. [BSD-3-Clause code](https://github.com/RobotWebTools/rosbridge_suite/blob/master/LICENSE). |
| [roslibjs](https://github.com/RobotWebTools/roslibjs) · [guide](https://github.com/RobotWebTools/roslibjs/blob/master/README.md) | JavaScript ROS client library for web-based interaction. | Useful with a compatible ROS bridge; not a complete teleop application by itself. [BSD license](https://github.com/RobotWebTools/roslibjs/blob/master/LICENSE). |

## Simulation collection and input devices

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [robosuite](https://github.com/ARISE-Initiative/robosuite) · [guide](https://github.com/ARISE-Initiative/robosuite/blob/master/README.md) | Native manipulation environments with human-input and demonstration-collection tools. | Match input device, robot and control mode; collected actions depend on that configuration. [MIT code](https://github.com/ARISE-Initiative/robosuite/blob/master/LICENSE). |
| [ManiSkill](https://github.com/haosulab/ManiSkill) · [guide](https://github.com/haosulab/ManiSkill/blob/main/README.md) | Simulation task tooling with teleoperation and demonstration collection routes. | Follow the supported device/task workflow and export schema. [Apache-2.0 code](https://github.com/haosulab/ManiSkill/blob/main/LICENSE); assets have separate terms, including noncommercial licenses. |
| [Isaac Lab](https://github.com/isaac-sim/IsaacLab) · [guide](https://github.com/isaac-sim/IsaacLab/blob/main/README.md) | Simulation learning framework with teleoperation devices and demonstration workflows. | Verify task, device and backend support for the chosen release. [BSD-3-Clause core](https://github.com/isaac-sim/IsaacLab/blob/main/LICENSE); simulator, extension and asset terms vary. |

## Recording and inspection components

| Project and official guide | What it provides | Availability and conditions |
|---|---|---|
| [rosbag2](https://github.com/ros2/rosbag2) · [guide](https://github.com/ros2/rosbag2/blob/rolling/README.md) | Timestamped ROS 2 message recording and replay. | Raw message logs require synchronization, schema interpretation and episode conversion for learning. [Apache-2.0 code](https://github.com/ros2/rosbag2/blob/rolling/LICENSE). |
| [MCAP](https://github.com/foxglove/mcap) · [guide](https://github.com/foxglove/mcap/blob/main/README.md) | Log format and libraries for timestamped multimodal messages. | A recording container, not an automatic action/observation training schema. [MIT code](https://github.com/foxglove/mcap/blob/main/LICENSE). |
| [Rerun](https://github.com/rerun-io/rerun) · [guide](https://github.com/rerun-io/rerun/blob/main/README.md) | Multimodal logging and visual inspection of live/recorded robot data. | Useful for collection review and alignment diagnosis; training schema conversion is application-specific. [MIT](https://github.com/rerun-io/rerun/blob/main/LICENSE-MIT) or [Apache-2.0](https://github.com/rerun-io/rerun/blob/main/LICENSE-APACHE). |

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

Suggest an entry or correction through an issue or pull request. Include an official project or repository, a concrete description of the available artifacts, and the upstream license or access conditions. Keep entries in this root README and place them in the most specific section. Useful projects under any open-source license family are welcome; identify restrictions on separate weights, designs, data, assets or dependencies.

This is a curated discovery directory, not a ranking or a claim that every project has been installed or reproduced. Review dates describe source inspection, not runtime testing. Links and release conditions can change; use the upstream release and its notices for your actual setup.

## License

The original directory text is available under the [MIT license](LICENSE). Listed projects, model weights, hardware designs, datasets and other artifacts retain their own licenses.
