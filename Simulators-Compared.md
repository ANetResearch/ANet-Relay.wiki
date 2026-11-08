# Simulators Compared

What the drone field uses, and where Relay's own simulator fits.

| Simulator | Basis | Typical use | Notes |
|---|---|---|---|
| Gazebo (Harmonic, Ionic, Jetty) | Open Robotics; ODE / DART physics, Ogre rendering | PX4 and ArduPilot SITL, ROS 2 robotics, sensors (cameras, lidar, IMU) | The current Gazebo (formerly Ignition). Harmonic is the long-term release most autopilot guides use; Gazebo Classic (version 11) reached end of life in January 2025 |
| PX4 SITL | PX4 firmware built for the host | Firmware development and testing with Gazebo, jMAVSim or no rendering | `make px4_sitl gz_x500` starts PX4 with Gazebo; jMAVSim is the older lightweight Java simulator |
| ArduPilot SITL | ArduPilot firmware built for the host | Firmware and mission testing; built-in physics models, or Gazebo, JSBSim (fixed wing), X-Plane, FlightGear and RealFlight as the physics backend | `sim_vehicle.py` with MAVProxy |
| Microsoft AirSim | Unreal Engine plugin | Photorealistic perception research | Archived by Microsoft; continued as Project AirSim and by the community fork Colosseum |
| NVIDIA Isaac Sim + Pegasus Simulator | Omniverse, PhysX, RTX rendering | Multirotor simulation with PX4 in Isaac Sim; synthetic data, robotics | Needs an RTX GPU |
| Aerial Gym | NVIDIA Isaac Gym / GPU physics | Reinforcement learning for aerial robots, thousands of parallel environments | Research framework (NTNU) |
| Flightmare, Agilicious | Unity rendering, fast dynamics; open hardware and software stack | Agile flight and drone racing research | University of Zurich |
| RotorS | Gazebo Classic, ROS 1 | Multirotor research models | No longer maintained with Gazebo Classic at end of life |
| gym-pybullet-drones | PyBullet | Reinforcement learning and control of Crazyflie-class quadrotors | Lightweight, Python only |
| MuJoCo | Google DeepMind physics engine | Control and learning; quadrotor models in MuJoCo Menagerie (Skydio X2, Crazyflie 2) | Fast, accurate contacts |
| Genesis | GPU physics platform | Large-scale learning, drone examples | Recent (2024) |
| Webots | Cyberbotics, open source | Education and robotics, DJI Mavic 2 Pro model, ArduPilot SITL support | Cross-platform |
| CoppeliaSim | Coppelia Robotics (formerly V-REP) | Robotics education, a quadcopter model | Scriptable scenes |
| Liftoff, VelociDrone, DRL Simulator | Commercial FPV simulators | Pilot training with a real radio over USB | Not programmable through MAVLink |
| RealFlight | Commercial RC simulator (Horizon Hobby) | RC pilot training; physics backend for ArduPilot SITL (FlightAxis) | Windows |

Choosing: train stick skills in an FPV simulator; test firmware and missions in PX4 or ArduPilot SITL with Gazebo;
research perception in Isaac Sim or an AirSim descendant; train policies at scale in Aerial Gym,
gym-pybullet-drones, MuJoCo or Genesis; write, judge and duel stick-level programs and agents in Relay.


See also [Simulator and Physics](Simulator-and-Physics) and [PX4 and ArduPilot SITL](PX4-and-ArduPilot-SITL).
