---
layout: project
title: Wind Turbine Design Project
description: text
technologies: [Fusion 360, Python, ANSYS CFD]
image: /assets/images/radiuspic.png
---

The report linked below details the design, fabrication, and wind tunnel evaluation of a three-blade model wind turbine rotor built to maximize steady-state power extraction and characterize operating performance under constant airflow. Bound by a maximum blade span of 6 in (finalized at 5.9 in), a standardized hub interface, a 2000 RPM speed ceiling, a 2.0 W torque-brake limit, and a structural factor of safety above 1, the team used iterative aerodynamic and structural simulation code to size the rotor before modeling it in Fusion 360. The final design pairs an untapered planform—chosen for simpler manufacturing and larger lifting area—with a cambered NACA 4412 airfoil and a continuous spanwise pitch twist calculated to optimize the local lift-to-drag ratio. Performance was evaluated through incremental torque-brake sweeps across four wind speeds (2.4, 3.0, 4.2, and 5.4 m/s), with three steady-state measurements of power, torque, and angular velocity recorded at each equilibrium point to quantify experimental uncertainty.

Across all four speeds, the rotor operated stably without structural failure, peaking at 1770 RPM while generating maximum recorded power ranging from 0.095 W at 2.4 m/s to 1.7 W at 5.4 m/s (reaching 1.9 W before the high-speed sweep was halted by the 2.0 W brake limit and centrifugal/resonance precautions). The complete sweeps confirmed the expected negative-quadratic power curves peaking immediately before stall, while maximum power scaled with the 3.5 power of wind speed—slightly steeper than the ideal cubic relationship—as turbine efficiency improved from 27% to 42% of the Betz limit at higher velocities. Because the spanwise twist was calibrated for an unachievable simulated design point of 10 m/s and 1500 RPM, testing at 2.4–5.4 m/s kept the blades below their optimal angle of attack; future iterations should therefore lower the spanwise pitch angles to better align with the actual wind tunnel operating envelope.


[Here is the Final Report]({{ "/assets/MAE_4272_Final_Group_Report.pdf" | relative_url }}) in PDF format.

