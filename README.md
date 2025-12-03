# Survey on the Role of Vision in Robotic Systems: Perception and Manipulation

This repository contains a survey paper completed for the **GMU - CS688 - Machine Learning** course in **Spring 2024**.  
The paper investigates how modern robotic systems leverage **computer vision** to support perception, planning, and manipulation. The survey highlights the shift from classical modular approaches to fully integrated vision-based robotic pipelines.

## Overview

Robotics has rapidly expanded beyond structured factory environments, driven by advances in sensing, especially camera-based vision systems.  
This survey reviews **10 research papers** exploring different components of the vision-manipulation pipeline:

- **Planning and manipulation**  
- **Object tracking**  
- **Object pose estimation**  
- **Robot state estimation**  
- **Scene reconstruction**

The goal is to understand how vision contributes to each manipulation subtask and to identify emerging trends in vision-driven robotic intelligence.

## Papers I Reviewed

I contributed to the survey by analyzing three papers, positioned in the pipeline as follows:

### **Perception → Object Pose Estimation**  
**1. Object Detection and Pose Estimation from RGB and Depth Data for Real-time, Adaptive Robotic Grasping**  
This paper presents a real-time RGB-D system for object detection and pose estimation to support adaptive grasping in cluttered environments.  
Using feature detection and homography-based pose estimation, the robot performs pre-trained canonical grasps efficiently with low computational load.  
Evaluations on a PR2 robot show robustness to clutter, occlusions, and lighting variations.

### **Grasping → One-Shot Task Learning**  
**2. One-Shot Imitation Learning: A Pose Estimation Perspective**  
This work tackles one-shot imitation learning using a single demonstration with no additional data collection.  
The method combines trajectory transfer with unseen object pose estimation to align the robot’s execution with the demonstration.  
Across 10 manipulation tasks, it achieves a **22% improvement over DOME**, with strong generalization to lighting and spatial variation.

### **Perception → Multi-View Object Pose Estimation**  
**3. Efficient Multi-View Object Recognition and Full Pose Estimation**  
This paper introduces an introspective multi-view method for efficient object recognition and full pose estimation.  
Initial single-view estimates are clustered and re-optimized using consistent multi-view information.  
The approach outperforms single-view and full multi-view baselines and demonstrates strong performance on cluttered, real-world robotic grasping tasks.

## Team Members

- Duc M. Nguyen
- Indra Anuraag Gade
- Rohit Reddy Bheemireddy
- Saad Abdul Ghani
