---
title: "Robotic Arm Control"
summary: "Robotic arm control and vision-guided manipulation, developed and tested in simulation before running on hardware."
icon: arm
order: 6
keywords: ["robotic arm", "motion control", "simulation", "vision-guided manipulation", "RM-501", "KUKA"]
image: ./rm-501-movemaster.jpg
imageAlt: "The red Mitsubishi RM-501 Movemaster II arm with an industrial camera on its wrist and notes marking each joint's axis and direction."
showcaseTitle: "Lab equipment"
showcase:
  - title: "Mitsubishi RM-501 Movemaster II: vision-guided picking"
    image: ./rm-501-vision-cell.jpg
    alt: "An overhead camera hangs from an aluminium frame in front of the red RM-501 arm, which carries a second camera on its wrist; red, yellow, blue and green cubes sit on a checkerboard calibration sheet on the table."
    text: "A small five-axis arm. The overhead camera on the frame and the camera on the wrist find the coloured cubes on the checkerboard, and the arm picks them up."
  - title: "KUKA six-axis arm on a linear track"
    image: ./kuka-arm.jpg
    alt: "A white KUKA six-axis arm with orange stripes on an orange linear track holds a plush bear in a red Chinese jacket in its gripper, while a masked student works the controller beside it."
    text: "Bought in 2006 and mounted on a linear track. For now it runs only under open-loop control, and it is being repaired."
  - title: "Guard robot (archived)"
    image: ./guard-robot.jpg
    alt: "An aluminium pan-tilt head on a cylindrical base, with a belt-and-pulley tilt drive on its side and an airsoft replica gun mounted on top."
    text: "A two-axis pan-tilt head driven by motors, belts and pulleys, with an airsoft replica on top. The project is archived."
clip:
  src: "/videos/kuka-open-loop.mp4"
  poster: "/videos/kuka-open-loop.webp"
  title:
    en: "The KUKA arm moving a plush toy under open-loop control"
    zh: "以開迴路方式操作 KUKA 手臂移動小熊玩偶"
  credit: "AI Application Laboratory, NCUE"
---

Getting a robotic arm to pick up and place objects reliably requires accurate motion control and a good understanding of the scene. Small arms in particular must deal with sensor noise, backlash and limited feedback, and every failed trial on real hardware costs time and risks damage.

We therefore develop arm control in simulation first. A model of the arm and its workspace lets us work out the kinematics, plan trajectories and tune controllers safely, and only then move the result to the physical arm and compare the two. Cameras locate the target, and the controller plans and executes the motion to reach it.

The lab has two arms. The Mitsubishi RM-501 Movemaster II is a small five-axis arm, set up with an overhead camera and a wrist camera for vision-guided picking. The KUKA six-axis arm sits on a linear track; for now it runs only under open-loop control and is being repaired (video below).

![Side view of the white KUKA arm on its orange linear track, holding a plush bear, with two students working at a whiteboard and a computer behind it.](./kuka-track.jpg)

The work connects to other lab directions. Depth from our [stereo 3D vision](../stereo-3d-vision/) work can supply target positions, and the feedback-control experience from embedded projects such as PatrolBot, which keeps a vehicle on course with an IMU and PID control, carries over to arm joints.

**Master's theses.** Students have studied [why a multi-joint arm malfunctions when the supply voltage varies](https://hdl.handle.net/11296/njk98b) and [the transient control of a SCARA arm](https://hdl.handle.net/11296/f2un7h).
