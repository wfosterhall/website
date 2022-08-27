+++
author = "Me"
title = "Bio-Inspired Pollination Robot"
date = 2020-10-01
description = "A summary of my team project completed as part of ISU's SHSSP."
summary = "A summary of my honours/capstone project as part of my engineering degree."
cover_image = "banner.jpg"
featured_image = "banner.jpg"
tags = [
    "Robotics",
    "Control",
    "Python",
    "Data Analysis"
]
categories = [
    "Projects",
    "Robotics",
    "Software",
    "Agriculture"
]
series = ["Projects"]
aliases = ["migrate-from-jekyl"]
+++

<!-- 
{{< notice tip >}}
This page looks better in light mode, see bottom right corner.
{{< /notice >}} -->
For my honours/capstone project I worked in a team of four on a Bio-inspired Pollination Robot.

Designed a bio-inspired Pollination Robot, based on the tailless FWMAV KU-Beetle developed at Konkuk University South Korea.

Validated the behaviour of the system.
Flaps at ~20 Hz

The system consisted of X subsystems and was developed using a systems engineering approach.

What did we do:

- New rapid manufacturing method
  - Using fibreglass PCB board
  - Cut using a commercial rapid PCB manufacturing (pcbway)

- hardware configuration
  - minimising weight
  - Arduino BLE, built in IMU bluetooth
  - motor driver and motor
  - pitch roll and yaw servos

- Prototype computer vision algorithm and demonstration for flower detection
  - Including separation of flower parts (stamen etc)
  - Using a wireless drone camera system
  - Transmitting to PC over radio
  - Using openCV to detect flowers

- designed some simple control loops for stabilisation
  - basic system ID on step responses in each axis
  - research outcome: method for FF estimation using onboard sensors

- Interfacing
  - Experimental setup
    - test rigs
    - what kind of tests were we doing.
  - Design of program for serial comms and recording data.
  - python, pyQT
  - This has served as a basis for future projects

- Pollination Subsystem
  - q tip soaked in special liquid
  - attached to a small motor with an offset wheel
  - vibrates the end of the tip at ~ 30 Hz, the same as a honey bee.

{{< figure src="/images/pollination/annotated_design.png" caption="An annotated CAD drawing of the Bioinspired Pollination Robot." >}}

{{< figure src="/images/pollination/manualCV.png" caption="Output from the Computer Vision subsystem." >}}

*Through numerical and CFD methods, four wing morphologies for a FW-MAV have been simulated and analysed. A simplified domain model was produced to simulate the flow environment caused by the flapping mechanics of a FW-MAV. The simplifications made were necessary to reduce the domain complexity and the solution time.*

*A number of turbulence model methods were investigated to ensure the validity of the solutions. It was found that modelling the sky boundary as an opening rather than a free slip wall and making use of a medium intensity turbulence model produce results closest to those found analytically. Furthermore, Richardson extrapolation and a grid convergence test was conducted with the results indicating valid results. The validity of the results was further supported by comparisons to analytical solutions where similar values for drag were found.*

*The results themselves presented a very similar distribution of lift and drag across all wing shapes tested. This was likely due to the static flow environment tested and the approximately equivalent surface areas of the wings.*

*Through these results, it is recommended to minimise the surface area parallel to the flow while maximising the area perpendicular to the flow to achieve optimal power efficiency. It is also necessary to conduct further experimentation and testing to verify the shape of the wing under the dynamic flow environments caused by the flapping mechanics of a FW-MAV.*

{{< figure src="/images/pollination/CombinedStream12.JPG" caption="[@willktam](https://github.com/willktam)" >}}

{{< figure src="/images/pollination/FF_Spectrum.png" caption="Readings from the systems onboard Inertial Measurement Unit (IMU) when flapping at 14Hz." >}}

From these spectrums we can see vibrations at the flapping frequency as well as its second and third harmonics. This finding led us to design an algorithm capable of calculating the flapping frequency using only the onboard IMU. This is the basis for our publication, *Effect of Flapping-Frequency on Attitude Estimation of a Tailless Flapping-Wing Micro Air Vehicle (2020)*, See below.

{{< figure src="/images/pollination/twoplatforms.jpg" caption="Two flapping wing pollination robots." >}}

Publication:

- [Effect of Flapping-Frequency on Attitude Estimation of a Tailless Flapping-Wing Micro Air Vehicle (2020) - Australasian Conference on Robotics and Automation (ACRA)](https://hdl.handle.net/2440/130709)
