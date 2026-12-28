# Autonomous Robot Navigation in a Procedurally Generated Maze

A collaborative university project developed for the **Robotic Systems** course. The project implements a simulated autonomous vehicle navigating through procedurally generated mazes, combining vehicle simulation, graph-based path planning, waypoint navigation, and feedback control.

The simulation runs in **Godot Engine**, while a **Python-based control system**, executed through Jupyter Notebook, communicates with the simulator to guide the robot along a precomputed sequence of waypoints.

## Features

- **Procedural Maze Generation:** Random maze generation using a randomized depth-first search algorithm, with user-configurable width and height.
- **Path Planning:** Breadth-First Search (BFS) to find a shortest path between the starting and destination cells.
- **Ackermann Steering:** Simulated vehicle model with independently calculated steering angles for the front wheels.
- **Feedback Control:** PID speed controller with output saturation and anti-windup, combined with proportional steering control.
- **Waypoint Navigation:** Sequential waypoint tracking, dynamic speed adjustment, and final waypoint approach.
- **Python–Godot Communication:** Custom UDP-based messaging layer for exchanging control commands and simulation data.
- **Performance Visualization:** Speed, steering, and trajectory plots generated during controller execution.
- **Trajectory Utilities:** Additional trajectory-generation and motion-control utilities included in the project library.

## Architecture

The project consists of two main components connected through a custom UDP-based communication layer.

### Godot Simulation

Godot is responsible for:

- Generating and rendering the maze.
- Computing the path using BFS.
- Simulating vehicle dynamics and Ackermann steering.
- Publishing vehicle position, orientation, speed, and waypoint information.
- Receiving steering and motor torque commands from Python.

### Python Control System

Python, executed through Jupyter Notebook, is responsible for:

- Implementing and tuning the speed PID controller and proportional steering controller.
- Communicating with the Godot simulation.
- Managing waypoint progression and final destination handling.
- Adjusting the target speed according to the distance and type of upcoming waypoint.
- Collecting and plotting speed, steering, and trajectory data.

### Communication

The two components communicate through a custom UDP-based messaging layer.

The communication system supports publishing and subscribing to variables such as vehicle position, speed, steering commands, motor torque, and waypoint information. It is a project-specific communication implementation rather than a standard DDS middleware.

## Project Structure

```text
.
├── Controls/
│   ├── dds.py
│   ├── image_reader.py
│   ├── mov.ipynb
│   └── requirements.txt
├── Godot/
│   ├── project.godot
│   ├── scenes/
│   ├── scripts/
│   └── assets/
├── lib/
│   ├── data/
│   ├── hardware/
│   ├── system/
│   └── utils/
└── README.md
```

## Requirements

- Godot Engine 4.x
- Python 3
- Jupyter Notebook
- NumPy
- Matplotlib

Install the Python dependencies using:

```bash
pip install -r Controls/requirements.txt
```

**Optional dependency:** OpenCV is required by the image acquisition utility (`Controls/image_reader.py`), but is not needed for the main maze navigation workflow.

```bash
pip install opencv-python
```

## Running the Project

The simulation and the Python controller must be started separately.

### 1. Start the Godot simulation

1. Open the `Godot/` project in Godot Editor.
2. Run the main scene.
3. Select the desired maze width and height from the initial menu.
4. Generate the maze and start the simulation.

### 2. Start the Python controller

1. Set up the Python environment and install the required dependencies.
2. Open `Controls/mov.ipynb` using Jupyter Notebook.
3. Execute the notebook cells to initialize the communication layer and controller.
4. The Python controller will communicate with the running Godot simulation and guide the robot through the maze.

### 3. Monitor the simulation

During execution, the notebook collects simulation data and generates plots showing:

- Target and actual speed.
- Steering command and angular error.
- Robot trajectory in the simulation plane.

## Technologies

- **Godot Engine / GDScript** – 3D simulation and vehicle dynamics.
- **Python** – Control algorithms and communication.
- **Jupyter Notebook** – Interactive controller execution and experimentation.
- **UDP / Sockets** – Communication between simulation and controller.
- **NumPy** – Numerical operations.
- **Matplotlib** – Performance visualization.
- **OpenCV** – Optional image acquisition utility.

## Contributions

This project was developed collaboratively.

### My Contributions

- Design, implementation, and calibration of the speed PID controller.
- Implementation and integration of Python–Godot communication.
- Waypoint navigation and progression management.
- Final waypoint approach and stopping behavior.
- Performance monitoring and visualization through the control notebook.

### Collaborator's Contributions

- Vehicle modeling and Ackermann steering implementation.
- Procedural maze generation.
- Path planning and BFS implementation.

## Academic Context

Developed collaboratively as part of the **Robotic Systems** university course.
