

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

# Aim:To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 

### AI Tools Required: 

# EXPERIMENT OVERVIEW

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project.
The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.
The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

EXPERIMENT PROCEDURE
Step 1 – Select the Engineering Problem
Choose one genuine problem from the student's 3rd-year or final-year project.
Step 2 – Write the Base Prompt
Write a simple prompt describing the engineering problem without using advanced prompting techniques.
Step 3 – Apply Different Prompting Techniques
Rewrite the same problem using at least four different prompting techniques.
For example:
Technique 1 – Straightforward Prompt
Suggest a method to detect crop diseases using computer vision.structure.
Run Experiments with ChatGPT:
Input the naïve prompt for each scenario and record the generated response.
Then input the corresponding basic prompt and capture that response.
Repeat this process for all selected scenarios to gather a full set of results.
Evaluate Responses : 
	Compare how ChatGPT performs when given naïve versus basic prompts and analyze the output based on Quality,Accuracy and Depth. Also analyse does ChatGPT consistently provide better results with basic prompts? Are there scenarios where naïve prompts work equally well?
Deliverables:
A table comparing ChatGPT's responses to naïve and basic prompts across all scenarios.
Analysis of how prompt clarity impacts the quality, accuracy, and depth of ChatGPT’s outputs.
Summary of findings with insights on how to structure prompts for optimal results when using ChatGPT.

#**STUDENT SUBMISSION FORMAT**
Each student/team should submit:
Project title and problem statement
Selected engineering scenario
Base prompt
Minimum four improved prompts using different techniques
AI-generated outputs
Comparison/evaluation table
Analysis and observations
Final selected prompting technique
Refined/final prompt
Engineering validation

**Conclusion**

# OUTPUT
Subject: Prompt Engineering
Project Title: Smart Parking System Using IoT

## 1. Aim

To compare different prompting techniques using ChatGPT for solving an engineering problem and evaluate their performance based on relevance, accuracy, completeness, clarity, feasibility and usefulness.

## 2. Objectives

To understand the importance of prompt engineering.

To develop different prompts for the same engineering problem.

To compare AI-generated responses.

To evaluate the quality and accuracy of AI outputs.

To identify the most effective prompting technique for engineering applications.

## 3. Project Title and Problem Statement

Project Title: Smart Parking System Using IoT

Problem Statement:

Finding available parking spaces in crowded areas is difficult and time-consuming. Drivers often spend extra time searching for empty parking slots.

The proposed system aims to develop an IoT-based smart parking solution that detects available parking spaces using sensors and computer vision and provides real-time parking information to users through a mobile application.

## 4. Selected Engineering Scenario

Scenario: Real-Time Parking Slot Detection

The system should:

Detect whether a parking slot is occupied or empty.

Collect parking information using sensors or cameras.

Process the collected information using a controller.

Send real-time updates to a cloud platform.

Display available parking slots through a mobile application.

## 5. Base Prompt (Naïve Prompt)

Prompt:

"Suggest a method to develop a Smart Parking System using IoT."

Expected AI Output:

A smart parking system can be developed using ultrasonic sensors, an ESP32 microcontroller, a cloud platform and a mobile application. Sensors detect vehicle presence and send information to the controller. The controller updates the cloud database, and users can view available parking spaces through the application.

## 6. Improved Prompts Using Different Techniques

Technique 1: Straightforward Prompting

Prompt:

"Explain how to develop a Smart Parking System using IoT. Describe the working principle, required components and applications."

AI-Generated Output:

A Smart Parking System uses sensors to detect vehicles in parking spaces. An ESP32 microcontroller collects sensor data and sends it to a cloud platform. The mobile application displays the availability of parking spaces.

Key points:

Ultrasonic sensors detect vehicles.

ESP32 processes sensor information.

Cloud storage maintains parking data.

Mobile applications display available slots.

Technique 2: Persona-Based Prompting

Prompt:

"Act as an experienced IoT engineer. Design a Smart Parking System for a crowded shopping complex. Explain the hardware components, software requirements, working principle, advantages and possible challenges."

<img width="1200" height="800" alt="image" src="https://github.com/user-attachments/assets/86eac54e-7475-40d9-a8fb-8daa5a066f51" />

AI-Generated Output:

As an IoT engineer, I recommend developing a smart parking system using ESP32, ultrasonic sensors and a cloud database.

Hardware Requirements:

ESP32 microcontroller

Ultrasonic sensors

Wi-Fi connectivity

Power supply

Software Requirements:

Arduino IDE

Embedded C

Cloud database

Mobile application

Working Principle:

Sensors detect the presence of vehicles.

ESP32 collects sensor readings.

The controller updates the cloud database.

The mobile application displays parking availability.

Advantages:

Saves time.

Reduces traffic congestion caused by parking searches.

Provides real-time information.

Challenges:

Sensor errors.

Network connectivity issues.

Power consumption.

Technique 3: Few-Shot Prompting

Prompt:

"Consider the following examples:

Example 1:
Input: Parking slot is empty.
Output: Display slot as AVAILABLE.

Example 2:
Input: Parking slot contains a vehicle.
Output: Display slot as OCCUPIED.

Now, using these examples, suggest a method to develop a Smart Parking System using IoT. Explain the detection process and how the system updates parking availability."

AI-Generated Output:

Based on the given examples, the system can classify each parking slot as AVAILABLE or OCCUPIED.

The ultrasonic sensors measure the distance between the sensor and the vehicle.

If the measured distance is below the configured threshold, the slot is classified as OCCUPIED.

If the measured distance is above the configured threshold, the slot is classified as AVAILABLE.

The ESP32 processes the readings and sends the updated status to the cloud database. The mobile application displays the current parking availability.

Technique 4: Structured Prompting

Prompt:

"Design a Smart Parking System using IoT. Present the solution in the following structure:

<img width="700" height="408" alt="image" src="https://github.com/user-attachments/assets/4d011daf-08b5-4945-8855-a5445247b886" />

Problem definition

System architecture

Required hardware components

Software requirements

Step-by-step working principle

Advantages

Limitations

Possible future improvements

Use simple technical language and provide a practical solution suitable for an engineering project."

AI-Generated Output:

1. Problem Definition:

Finding available parking spaces is difficult in crowded areas.

2. System Architecture:

The system consists of sensors, an ESP32 controller, a cloud database and a mobile application.

3. Hardware Components:

ESP32

Ultrasonic sensors

Power supply

Connecting wires

4. Software Requirements:

Arduino IDE

Embedded C

Cloud database

Mobile application

5. Working Principle:

Sensors detect vehicle presence.

ESP32 reads sensor values.

Parking status is calculated.

Data is transmitted to the cloud.

The application displays available spaces.

6. Advantages:

Real-time monitoring.

Efficient parking management.

Reduced searching time.

7. Limitations:

Sensor accuracy depends on installation.

Internet connectivity is required for remote updates.

System cost increases with the number of parking slots.

8. Future Improvements:

AI-based vehicle detection.

Online parking reservations.

Automatic payment integration.

## 7. Comparison and Evaluation Table

The following scores are illustrative evaluation scores for the sample responses. Actual scores should be assigned after testing the prompts in ChatGPT.

f<img width="1774" height="887" alt="image" src="https://github.com/user-attachments/assets/d3d7e49b-328d-44bc-b58e-58eabc9c6063" />

## 8. Analysis and Observations

The naïve prompt generates a general answer but does not provide sufficient technical details.

Straightforward prompting produces a clearer response by specifying the required information.

Persona-based prompting provides an engineering-oriented response with practical components and challenges.

Few-shot prompting helps ChatGPT understand the expected input-output pattern through examples.

Structured prompting produces an organized response with separate sections.

The quality of AI responses depends on the clarity, context and details provided in the prompt.

Overall Observation:

Improved prompts generally provide more useful and complete responses than basic prompts. However, simple prompts can work equally well for simple questions.

## 9. Final Selected Prompting Technique

Selected Technique: Structured Prompting

Structured prompting is selected because it provides an organized and detailed engineering solution. It covers system architecture, hardware, software, working principles, advantages and limitations.

It also makes the AI-generated response easier to understand, evaluate and implement.

## 10. Refined / Final Prompt

"Act as an experienced IoT engineer. Design a practical Smart Parking System using IoT for a crowded parking area.

Include the following details:

Problem definition.

System architecture with a block diagram.

Required hardware and software components.

Working principle with step-by-step explanation.

Method for detecting available and occupied parking slots.

Communication between the controller and cloud platform.

Advantages and limitations.

Testing methods and possible future improvements.

Use simple technical language and suggest an affordable solution suitable for an engineering student project."

## 11. Engineering Validation

The proposed solution should be validated through practical testing before claiming successful implementation.

Validation Procedure:

Connect ultrasonic sensors to the ESP32 controller.

Configure a distance threshold for vehicle detection.

Test the sensor with empty and occupied parking slots.

Compare sensor readings with the actual parking condition.

Verify whether the ESP32 correctly classifies each slot.

Check whether the cloud database receives updated information.

Verify whether the mobile application displays the correct parking status.

Validation Parameters:

Detection accuracy.

Response time.

Sensor reliability.

Cloud communication.

Correct display of parking availability.

Expected Result:

The system should correctly identify empty and occupied parking slots and update their status in the mobile application. Actual performance must be confirmed through hardware testing.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/a29907aa-c519-4257-a914-fe4a04280a9a" />

## 12. Conclusion and Result

The experiment compared four improved prompting techniques with a basic prompt using the Smart Parking System as an engineering scenario.

The results show that prompt clarity and structure have an important impact on the quality of ChatGPT responses.

Persona-based, Few-Shot and Structured Prompting provide useful improvements in different situations. Structured Prompting is selected as the final technique because it produces organized and comprehensive engineering solutions.

Result: Different prompting techniques were studied and compared. Structured Prompting was identified as a suitable technique for obtaining detailed and well-organized engineering solutions.
# RESULT: 
The prompt for the above said problem executed successfully
