<h1 align="center">Joban Gill</h1>
<h3 align="center">SFU Computer Engineering Student</h3>

<p align="center">
  <a href="mailto:jsg56@sfu.ca"><img src="https://img.shields.io/badge/Email-jsg56%40sfu.ca-1f6feb?style=for-the-badge" alt="Email"></a>
  <a href="https://github.com/joban123321"><img src="https://img.shields.io/badge/GitHub-joban123321-24292f?style=for-the-badge&logo=github" alt="GitHub"></a>
</p>

---

## About Me

I'm a third-year Computer Engineering student at **Simon Fraser University**. I enjoy projects where hardware and software meet, from digital logic and circuit assembly to embedded C and web interfaces.

## Featured Projects

### [HUSS: Self-Balancing Person-Following Robot](https://github.com/joban123321/ENSC-351-Project)
**C · BeagleY-AI · Embedded Linux · libwebsockets · JavaScript**

A two-wheeled robot that balances itself and follows a person wearing an AprilTag at a set distance. Built by a five-person team for ENSC 351 (Embedded and Real-Time System Software).

**My part: web and streaming**

- Built the robot's HTTP and WebSocket server in C with libwebsockets, streaming camera frames, detection boxes and robot status to the browser
- Developed most of the browser dashboard (HTML, CSS, JavaScript) with Follow, Manual and Stop modes and click-to-switch targeting
- Wrote click-to-person matching that keeps about 2 s of box history, so a click is checked against the frame the user was looking at even though the video lags the camera
- Secured control with a shared token, WebSocket origin checks, connection limits and a temporary lockout after repeated wrong tokens
- Wrote an MJPEG stream reader with automatic reconnect and recovery from corrupt data as a second video source
- Fixed a stall where the web loop could block on idle sockets and stop publishing settings or shutting down
- Added tests for click matching, authentication and WebSocket messages, plus a standalone demo with simulated detections

### RISC-V CPU Pipeline Simulator
**C · RISC-V Assembly · Linux · Bash**

A simulator that models how a five-stage RISC-V processor executes programs, cycle by cycle.

- Models instruction fetch, decode, execute, memory access and writeback
- Handles pipeline hazards with detection, data forwarding, stalling and flushing
- Added configurable cache simulation and dynamic branch prediction as part of a team, reaching a 95% cache hit rate and 7.15× simulated speedup on a vector cross-product benchmark
- Validated with automated regression tests and comparison against reference execution traces

### Elevator Control System
**VHDL · FSM · FPGA**

A digital elevator controller designed in VHDL and run on an FPGA board.

- Built the control logic as a finite-state machine that manages floor requests and elevator movement
- Used directional scheduling to decide the order in which requests are served
- Checked the controller's behaviour in simulation before putting it on hardware
- Implemented the design on an FPGA board to validate the system

### Interplanetary Alliance Recruitment System
**C++ · OOP · Linked Lists**

A C++ program for managing the records of applicants in a recruitment system.

- Designed with object-oriented programming to organize and manage applicant records
- Built linked-list-based storage in C++ supporting insertion, deletion, search and merge operations
- Enabled efficient management of recruitment records as applicants are added, removed or combined

### Foldable Bike Design
**SolidWorks · Engineering Drawings**

A compact folding bike frame for urban commuters, designed by a seven-person ENSC 204 team.

- Compared three folding mechanisms (mid-frame rotation, wheel pivot and rod hinge) on strength, folding efficiency and buildability
- Modelled the parts in SolidWorks, including the frame, hinges, handlebars, seat clamp, wheels and fasteners
- Assembled the model with concentric, coincident and parallel mates to simulate the folding motion
- Produced multi-view engineering drawings with dimensions and orthographic projections
- Built and tested a physical prototype of the folding mechanism

### Automated LEGO Sorter
**Arduino · Sensing · Embedded Control**

- Team project that automatically sorts LEGO pieces by colour and size
- Combines sensing, embedded control logic and mechanical sorting in one system

### Electronic Dice Circuit
**PCB Assembly · Soldering · Testing**

- Assembled and soldered SMD and through-hole components onto a PCB
- Read the schematics and checked circuit connections with a digital multimeter

## Experience

### Electrician Assistant
**MSD Electrical Contracting · Surrey, BC · Sep 2023 – Apr 2024**

- Assisted licensed electricians on residential and commercial projects
- Helped with wiring, conduit installation and device mounting while following project specifications
- Organized tools, materials and work areas before installations so the team could finish scheduled tasks efficiently
- Communicated with team members on job sites and followed electrical safety procedures

### Cashier & Shelf Stocker
**Circle K · Surrey, BC · Apr 2022 – Jan 2023**

- Processed cash and card transactions accurately in a fast-paced retail environment
- Communicated with customers and coworkers while providing customer service
- Managed stocking and inventory, prioritizing work to keep shelves organized and supplied

## Tech Stack

**Languages**

![C](https://img.shields.io/badge/C-555555?style=for-the-badge&logo=c)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-e16737?style=for-the-badge)
![RISC-V](https://img.shields.io/badge/RISC--V_Assembly-283272?style=for-the-badge&logo=riscv)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![VHDL](https://img.shields.io/badge/VHDL-6e4a7e?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript)

**Hardware & Tools**

![Arduino](https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-222222?style=for-the-badge&logo=linux)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![SolidWorks](https://img.shields.io/badge/SolidWorks-b22222?style=for-the-badge)
![LTspice](https://img.shields.io/badge/LTspice-7a0019?style=for-the-badge)
![Quartus](https://img.shields.io/badge/Quartus_Prime-0071C5?style=for-the-badge)
