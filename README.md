ADAPT-CAL: Autonomous Edge Calibration Framework
Overview
ADAPT-CAL is a hyper-local, closed-loop sensor calibration framework designed to solve "Insidious Sensor Drift" (thermal bias and mechanical degradation) in Automated Guided Vehicles (AGVs) and industrial robotics. By shifting the calibration pipeline entirely to the edge, this architecture eliminates the unpredictable network latency associated with cloud-based predictive maintenance.

This repository contains the Python Prototyping Phase of the pipeline, which models the logic before final deployment in C++ on bare-metal hardware.

Project Context
Institution: Jyothy Institute of Technology, Bengaluru

Department: Artificial Intelligence and Machine Learning (6th Semester)

Project Guide: Dr. Soumya K N

Development Team:

Yeshwanth Krishna Gojjala

Vijayaditya M

Sai Nikhil K G

Shamanth S

Lokesh P S

Target Hardware
Microcontroller: ESP32-S3 (Strict 512KB SRAM constraint)

Sensors: MPU6050 (6-DOF IMU) & HC-SR04 (Ultrasonic)

Repository Structure: The 4-Stage Pipeline
This repository is split into four Jupyter Notebooks (.ipynb), representing the sequential data flow of the ADAPT-CAL architecture:

1. Sim2Real Data Generation (Phase_1_Sim2Real.ipynb)
Overcomes data scarcity by mathematically synthesizing planar, ground-based AGV physics (straight-line acceleration, flat turns). It programmatically injects synthetic thermal bias and scale drift into the baseline movement data to train the AI without requiring months of physical sensor degradation.

2. Adaptive Kalman Filter (Phase_2_AKF.ipynb)
Acts as the signal processor. It takes the noisy, drifting raw sensor data and splits it into two distinct arrays:

Part A (Clean State): The noise-scrubbed true physical position of the robot.

Part B (Residual Error): The mathematical "Reality Gap" isolating the drift anomaly.

3. TinyML 1D-CNN Classifier (Phase_3_CNN_Classifier.ipynb)
An edge-optimized neural network built in TensorFlow/Keras and quantized to INT8 using LiteRT. It ingests a 64-sample sliding window of the Part B residual error. By analyzing the spatial-temporal "shape" of the noise, it outputs a specific drift classification (e.g., Thermal Bias Drift vs. Healthy Jitter).

4. Physics Validator & Finite State Machine (Phase_4_Validator_FSM.ipynb)
The safety and execution layer.

Physics Validator: Cross-references the AI's proposed hardware fix against the Part A Clean State to ensure the correction obeys the real-world laws of physics (preventing AI "hallucinations" that imply the robot teleported).

Finite State Machine (FSM): A temporal safety buffer that waits for consecutive, sustained confirmations of drift before authorizing the autonomous, closed-loop EEPROM register rewrite to physically calibrate the sensor.
