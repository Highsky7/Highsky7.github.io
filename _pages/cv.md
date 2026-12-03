---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

## Education

- Integrated M.S.–Ph.D. Program, MINT LAB, Korea University, Seoul, Korea &nbsp;·&nbsp; *Currently enrolled*
- B.S. in Mechanical Engineering, Konkuk University, Seoul, Korea &nbsp;·&nbsp; *Mar 2019 – Aug 2026 (Graduated)*

---

## Publications

**TDSR-VLA: Transition-aware Denoising Sequence Representations for Vision-Language-Action**

Dongwoo Kim\*, Keunho Song\*, **Seungmin Lee\***, Hwanhee Ju, Eun Sang Cha, Daekyum Kim (*Equal contribution / co-first authors*)

- **European Conference on Computer Vision (ECCV), 2026**, vol. 17070, pp. 508–526 · **Poster**
- **Research focus:** Reuses transition-aware denoising representations from a diffusion-based visual planner to condition a flow-matching action expert for robotic manipulation.
- [Project page](https://mintlab.korea.ac.kr/TDSR-VLA/index.html) · [Paper](https://mintlab.korea.ac.kr/TDSR-VLA/paper/TDSR-VLA.pdf) · [Code](https://github.com/mintlabkorea/TDSR-VLA) · [DOI](https://doi.org/10.1007/978-3-032-37013-6_27)

---

## Research Experiences

**Integrated M.S.–Ph.D. Student**
MINT LAB, Korea University, Seoul &nbsp;·&nbsp; *Current*

Joined MINT LAB as an Undergraduate Research Intern in November 2025; now enrolled in the integrated M.S.–Ph.D. program.

- Designed and implemented training scripts and data preprocessing pipelines tailored to the lab's Vision-Language-Action (VLA) model architecture
- Built real-time visualization tools to monitor and evaluate LeRobot policy performance on LIBERO simulation benchmarks
- Created a gravity compensation controller node with data recording option using the Pinocchio library on OpenArm v0.3 hardware
- Built a data collection pipeline for VLA model training, recording teleoperated demonstrations into the LeRobot dataset format with synchronized image observations, joint states, and action labels
- Implemented distributed inference architecture using ZeroMQ to enable server-side inference on remote GPU clusters and closed-loop robotic control
- Developed AnchorMix-VLA, a recurrent vision-language-action model using gated anchor mixing, and evaluated it on LIBERO manipulation tasks

---

## Project Experiences

*(Prioritized by relevance and key achievements)*

**Korean ARPA-H Frailty Zero Project | Multimodal Frailty Assessment**
Medical Imaging and Research Data Management &nbsp;·&nbsp; *Mar 2026 – Present*

- Preprocessed five public medical imaging datasets and fine-tuned MedSigLIP with LoRA
- Improved mean kNN macro-F1 from 0.648 to 0.729 across eight medical imaging datasets
- Catalogued 38 public datasets across six categories and tracked data deliveries from partner sites

**The 2025 Army Chief of Staff Cup National Defense Robot Competition**
Software Team Lead &nbsp;·&nbsp; *Jul 2025 – Sep 2025*

- **Achievement:** Hanwha National Defense Award (2nd Place, Sponsored by Hanwha AeroSpace)
- **Repository:** [DolbotX](https://github.com/Highsky7/DolbotX)
- Designed a mission-critical perception system for autonomous pick-and-place operations
- Engineered a high-accuracy pipeline integrating a custom YOLOv8 model with multi-class drivable area segmentation, and converted PyTorch weights to ONNX format for optimized inference
- Spearheaded the integration of the vision module with robotic manipulator controls via ROS2 services for precise autonomous execution

**2025 Hanyang University Consortium & 2025 E2 Festa Creative Capstone Design Competition**
Speech Recognition Developer &nbsp;·&nbsp; *Nov 2025*

- **Achievement:** 1st Place (Hanyang University Consortium) &amp; Minister of Trade, Industry and Energy Award (E2 Festa Engineering Education Festival)
- Developed a speech recognition and text extraction algorithm utilizing OpenAI's Whisper model
- Implemented noise attenuation filters to enhance recognition accuracy in noisy environments

**The 4th International University Student EV Autonomous Driving Competition**
Team Lead, Perception &nbsp;·&nbsp; *Jan 2025 – Jul 2025*

- **Achievement:** 2nd Place among 26 international universities
- **Repository:** [YOLOTL](https://github.com/Highsky7/YOLOTL)
- Directed the development of a real-time lane segmentation algorithm, decision module, and system integration on a 1/5-scale EV
- Developed a large-scale custom Bird's-Eye-View (BEV) lane dataset and trained a novel segmentation model (YOLOTL)
- Integrated the vision system with ROS1 for path generation and implemented a pure pursuit lateral controller
- Designed a decision module to dynamically adjust the EV's steering angle based on real-time track conditions
- Managed a hybrid environment using bash scripts and Python virtual environments to handle dependency conflicts between VoxelNeXt and YOLOTL packages

**aMAP Innovator Championship 2025**
Team Lead, Vision Systems &nbsp;·&nbsp; *Sep 2025*

- **Achievement:** 4th Place out of 38 highly competitive teams
- Designed and implemented a robust computer vision system to accurately detect a 1/5 scale vehicle and classify traffic lights with 4 signals

**Self-Designed Semester Project: DolbotX Robot Platform**
Project Lead &nbsp;·&nbsp; *Sep 2025 – Dec 2025*

- Developed the "DolbotX" general-purpose robot platform by integrating advanced perception and control modules into a versatile, autonomous system

**Graduation Project: CARLA Autonomous Driving Base Controller**
System Lead &nbsp;·&nbsp; *Mar 2025 – Jul 2025*

- **Repository:** [CARLA\_Base\_Controller](https://github.com/Highsky7/CARLA_Base_Controller)
- Integrated the CARLA simulator with ROS1 via a ROS bridge
- Designed and validated a base controller (PID for longitudinal, Pure Pursuit for lateral) as a fallback mechanism for high-level controller failure

---

## Skills

**Programming Languages**
- Python &nbsp;·&nbsp; C++

**Machine Learning & Deep Learning**
- PyTorch &nbsp;·&nbsp; LeRobot &nbsp;·&nbsp; Ultralytics (YOLOv8) &nbsp;·&nbsp; Hugging Face Transformers &nbsp;·&nbsp; ONNX

**Robotics & Simulation**
- ROS &nbsp;·&nbsp; ROS2 &nbsp;·&nbsp; MuJoCo &nbsp;·&nbsp; CARLA Simulator

**Computer Vision**
- OpenCV &nbsp;·&nbsp; NumPy

**Infrastructure & Tools**
- ZeroMQ &nbsp;·&nbsp; Git / GitHub &nbsp;·&nbsp; Linux

---

## Awards & Honors

| Year | Award | Competition / Organization |
|------|-------|---------------------------|
| 2026 | 2025 2nd Semester Dean's List | Konkuk University |
| 2025 | Minister of Trade, Industry and Energy Award | 2025 E2 Festa Creative Capstone Design Competition |
| 2025 | **Hanwha National Defense Award — 2nd Place** (Sponsored by Hanwha AeroSpace) | 2025 Army Chief of Staff Cup |
| 2025 | **1st Place** | 2025 Hanyang University Consortium Creative Capstone Design Competition |
| 2025 | **2nd Place** (26 international universities) | 4th Int'l University Student EV Autonomous Driving Competition |
| 2025 | 4th Place (38 teams) | aMAP Innovator Championship |
| 2025 | 2025 1st Semester Dean's List | Konkuk University |
| 2024 | Bronze Award | 4th Dalseo National University Student Invention Idea Contest |
| 2024 | Design Award | 3rd Future Automobile Software Contest |

---

## Projects

See [Portfolio](/portfolio/) for detailed descriptions for some projects below.

| Project | Role | Technologies |
|---------|------|--------------|
| Korean ARPA-H Frailty Zero Project (Multimodal Frailty Assessment) | Medical Imaging &amp; Research Data Management | PyTorch, MedSigLIP, LoRA, Python |
| [DolbotX — National Defense Robot](https://github.com/Highsky7/DolbotX) | Software Team Lead | YOLOv8, ONNX, ROS2, Python |
| Capstone: Speech Recognition System | Speech Recognition Developer | Whisper, Python |
| [YOLOTL — EV Autonomous Driving](https://github.com/Highsky7/YOLOTL) | Team Lead, Perception | PyTorch, ROS1, Lane Segmentation |
| aMAP Innovator Championship | Team Lead, Vision Systems | Computer Vision, Python |
| DolbotX Robot Platform (Self-Designed) | Project Lead | ROS2, Perception, Control |
| [CARLA Base Controller](https://github.com/Highsky7/CARLA_Base_Controller) | System Lead | CARLA, ROS1, PID, Pure Pursuit |
