# Traffic Light Controller with Emergency Vehicle Priority System

A VHDL-based intelligent Traffic Light Controller designed using a Finite State Machine (FSM) to efficiently manage traffic flow while providing priority to emergency vehicles such as ambulances, fire trucks, and police vehicles. The project was implemented and verified using **AMD Vivado 2023.2**.

---

## Project Overview

Conventional traffic light systems operate on fixed timing sequences and cannot respond to emergency situations. This project introduces an intelligent traffic control system capable of detecting emergency vehicle requests and dynamically overriding the normal traffic sequence to provide immediate right-of-way.

The controller is implemented using VHDL and follows a modular architecture suitable for FPGA implementation.

---

## Key Features

- Intelligent Traffic Signal Control
- Emergency Vehicle Priority
- Finite State Machine (FSM) Based Design
- Automatic Signal Transition
- RTL Design using VHDL
- Behavioral Simulation
- FPGA Compatible Implementation
- Modular Architecture

---

## Technologies Used

- VHDL
- AMD Vivado 2023.2
- Artix-7 FPGA
- RTL Design
- Digital Electronics
- Finite State Machine (FSM)

---

## Project Architecture

Traffic Light Controller

├── FSM Controller

├── Signal Timer

├── Emergency Vehicle Detection

├── Priority Logic

└── Traffic Signal Output

---

## Working Principle

1. The controller normally operates in a predefined traffic signal sequence.
2. A timer controls the duration of each traffic signal.
3. When an emergency vehicle request is detected, the priority logic immediately interrupts the normal sequence.
4. The corresponding lane receives a green signal while all other directions remain stopped.
5. After the emergency condition is cleared, the controller safely resumes the normal traffic cycle.
6. The complete design is verified through behavioral simulation in AMD Vivado.

---

## Skills Demonstrated

- VHDL Programming
- RTL Design
- FPGA Development
- Finite State Machine (FSM)
- Digital Logic Design
- Traffic Control Algorithms
- Simulation & Verification
- Hardware-Oriented System Design

---

## Applications

- Smart City Traffic Management
- Intelligent Transportation Systems (ITS)
- Emergency Vehicle Routing
- Urban Traffic Signal Control
- FPGA Learning and Research
- Digital Electronics Education

---

## Future Enhancements

- Vehicle Density Detection
- AI-Based Traffic Optimization
- IoT-Based Traffic Monitoring
- Sensor Integration
- Pedestrian Crossing Control
- Multiple Intersection Coordination
- Real-Time FPGA Deployment

---

## Repository Structure

```
Traffic-Light-Controller/
│── Source_Code/
│── Testbench/
│── Simulation/
│── RTL/
│── Images/
│── Documentation/
└── README.md
```

---

## Screenshots

### RTL Schematic

> *(Add RTL Screenshot Here)*

### Simulation Waveform

> *(Add Simulation Waveform Here)*

### State Diagram

> *(Add FSM State Diagram Here)*

---

## Author

**Mohammad Rahil Khan**

Final Year B.Tech – Electronics & Computer Engineering

MIT Chhatrapati Sambhajinagar

GitHub: https://github.com/Raaahil

---

## License

This project is developed for academic, research, and learning purposes.
