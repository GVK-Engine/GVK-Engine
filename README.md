# Vamshi Krishna Gadde

**Robotics engineer. Perception and autonomy.**
MS Robotics and Autonomous Systems Engineering, Arizona State University, Dec 2026. Tempe, AZ.

**Portfolio:** https://vamshikrishna-gadde.vercel.app

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GVK-Engine/GVK-Engine/output/github-snake-dark.svg">
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/GVK-Engine/GVK-Engine/output/github-snake.svg">
</picture>

---

## Why I do this

I studied mechanical engineering. Then I switched to robotics, because I wanted to build things that move and think, not just things that hold still.

What hooked me is the failure. A robot works in the demo and breaks in the parking lot. I want to know exactly why, with numbers, and then fix it.

So I build from scratch and I measure. Not tutorials. Not wrappers. The actual math, the actual physics, the actual code, run on real sensor data.

---

## The story so far

**1. Where does perception break?**
I started with the sensors. Twelve projects on KITTI, nuScenes and my own footage from the ASU campus. The biggest surprise: a detector lost 58.4% of its accuracy moving from KITTI to nuScenes, and the cause was sensor density, not the scene. One LiDAR gives 121k points per scan, the other gives 34k.

**2. How does a robot decide when it cannot trust what it sees?**
Next I moved to decisions. BEES-Sentry is twelve robots holding a ring around a moving vehicle, even as robots get destroyed. No commander, nothing broadcast.

**3. Does it still work on real machines?**
Then I took it to hardware: a drone that lands on a colored pad, an iRobot Create 3 that avoids obstacles, a 600 mm robot arm solving a maze. The gap between simulation and hardware is where I learned the most.

---

## Numbers I still think about

```
Detection drop, KITTI to nuScenes:                 58.4%
Depth error improvement from sensor fusion:        44x at 0-10m
My tracker vs the published paper:                 95.1% MOTP vs 77.5%
Where LiDAR planning stops being safe:             40m
Detection drop in Arizona sun:                     56.5%
The 68M model vs the 3.2M model in glare:          the big one did worse
Monte Carlo trials on overconfidence:              11,000
Simulation vs hardware spacing, 12 robots:         3.4 deg vs 8.4 deg
Paired runs proving a filter did nothing:          100, zero difference
```

---

## Multi-robot autonomy

| Project | What I found | Stack |
|---------|--------------|-------|
| [BEES-Sentry](https://github.com/GVK-Engine/BEES-Sentry) | Twelve robots hold a ring around a moving vehicle as they are destroyed. Bearing control never recovers after a loss. Gap control is back at the optimum in 1.1 s. Simulation held 3.4 deg of spacing error and twelve real robots held 8.4. The cause was ring radius, not the controller. I shipped the negative result too: W-MSR does nothing on a ring, 100 paired runs, exactly zero difference. | ROS 2, Gazebo, Robotarium, CBF QP |

---

## Perception series: where does it break?

| Project | What I found | Stack |
|---------|--------------|-------|
| [LiDAR Obstacle Detection](https://github.com/GVK-Engine/day-001-lidar-obstacle-detection) | 28 objects in 86 ms. Voxel size is a safety decision. At 0.4 m it creates ghost detections that cause phantom braking. | Python, Open3D, KITTI |
| [Stereo Camera Depth Safety](https://github.com/GVK-Engine/day-002-stereo-depth-analysis) | Error is 1.04 m at 0-10 m and 8.81 m past 50 m. It is not just large, it is unpredictable. | OpenCV, NumPy, KITTI |
| [PointPillars 3D Detector](https://github.com/GVK-Engine/day-003-pointpillars-3d-detector) | A 2.5M parameter detector built from scratch, no pretrained weights. Loss dropped 98.9% in 10 epochs. | PyTorch, KITTI |
| [Multi-Camera BEV Perception](https://github.com/GVK-Engine/day-004-bev-perception) | 178 objects from 6 cameras in one top-down view. The flat ground assumption breaks for tall objects. | OpenCV, nuScenes |
| [Multi-Object Tracking (SORT)](https://github.com/GVK-Engine/day-005-multi-object-tracking) | 95.1% MOTP against the paper's 77.5%, at 1158 FPS on CPU. The bottleneck is always the detector. | NumPy, SciPy, filterpy |
| [Semantic Segmentation on ROS 2](https://github.com/GVK-Engine/day-006-semantic-segmentation) | 52.6 FPS once warm, 4.5 FPS on frame one. GPU warmup is real and most benchmarks hide it. | PyTorch, CUDA, ROS 2 |
| [Adverse Weather Perception](https://github.com/GVK-Engine/day-007-adverse-weather-perception) | Rain at 100 mm/hr is survivable. Fog below 75 m is not. They fail in different ways and need different safety responses. | NumPy, Marshall-Palmer |
| [LiDAR-Camera Depth Completion](https://github.com/GVK-Engine/day-008-depth-completion) | 44x lower error at 0-10 m. Full coverage from 4.1% sparse LiDAR. | OpenCV, NumPy, KITTI |
| [Domain Shift Analysis](https://github.com/GVK-Engine/day-009-domain-shift) | The 58.4% drop from KITTI to nuScenes. Root cause: sensor density, not scene. | PyTorch, YOLOv8, KITTI, nuScenes |
| [Neural Occupancy Network](https://github.com/GVK-Engine/day-010-occupancy-network) | Planning becomes unsafe at 40 m, where confirmed-free and assumed-free space look the same. 400k training samples. | PyTorch, CUDA, KITTI |
| [ASU Campus Perception](https://github.com/GVK-Engine/day-011-asu-perception) | 56.5% detection drop in Arizona sun. The 68M YOLOv8x did worse than the 3.2M nano in glare. You cannot scale your way out of a distribution mismatch. | YOLOv8, OpenCV, real footage |
| [Series 1 Capstone](https://github.com/GVK-Engine/day-012-series1-capstone) | All eleven projects in one video. | Python, OpenCV, Matplotlib |

---

## Standalone research

| Project | What I found | Stack |
|---------|--------------|-------|
| [AV Overconfidence Death Zone Mapper](https://github.com/GVK-Engine/av-overconfidence-mapper) | Under glare, confidence stays at 82% while accuracy falls to 41%. The danger zone starts at 53% degradation, and confidence and accuracy begin to split 20 points earlier. Checked on 11,000 Monte Carlo trials and real KITTI footage. | PyTorch, YOLOv8, NumPy, SciPy |

---

## Robots and control

| Project | What it does | Stack |
|---------|--------------|-------|
| [CartPole LQR](https://github.com/GVK-Engine/CartPole-LQR-Controller-ROS2) | Balances a cart-pole with LQR | ROS 2 |
| [Boustrophedon Navigator](https://github.com/GVK-Engine/SpaceRobotics-Boustrophedon-Navigator) | Lawnmower coverage with PD control | ROS 2 |
| [MyCobot Digital Twin](https://github.com/GVK-Engine/MyCobot600-DigitalTwin-MazeSolver) | Vision-based maze solver on a MyCobot Pro 600 | MATLAB, Python |
| [MonoPaw](https://github.com/GVK-Engine/foldable-canine-leg-monopaw) | Single-leg canine gait testbed, foldable 5-layer laminate | ESP32 |
| [Cylinder Detection](https://github.com/GVK-Engine/assignment1-perception) | RANSAC point-cloud pipeline | ROS 2 |

---

## Where I learned the most

Before ASU I tested autonomous drone systems at TiHAN, IIT Hyderabad, and did FEA work at Sravani Turbo Engineering.

Both taught me the same thing. The gap between simulation and real hardware is where the interesting failures live. In BEES-Sentry it cost me days inside a controller that turned out to be correct.

---

## Toolbox

```
Languages        Python, C++, MATLAB
Deep learning    PyTorch, torchvision, Ultralytics YOLOv8
Vision           OpenCV, Open3D, PCL, imageio
Robotics         ROS 2 (Humble and Jazzy), Gazebo Harmonic, rclpy, TF2, rosbag2
Datasets         KITTI, nuScenes, MOT17, Cityscapes, my own campus footage
Hardware         iRobot Create 3, Robotarium GRITSBot, RTX 4050 6GB
Tools            Git, Linux, CMake, colcon, pytest, VMware Ubuntu, CUDA 12.4
```

---

## What I am looking for

Autonomy Engineer, Field Autonomy Engineer, Perception Engineer or Robotics Engineer roles.

Available full-time now. F-1, OPT filed, eligible for the 24-month STEM extension.

---

## Say hi

- Email: [vgadde5@asu.edu](mailto:vgadde5@asu.edu)
- LinkedIn: [linkedin.com/in/vamshikrishna-gadde9999](https://linkedin.com/in/vamshikrishna-gadde9999)

*Real data. Real findings. Real code.*
