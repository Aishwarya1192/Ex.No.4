# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting
 DATE:6.12.26                                                                            
 REGISTER NUMBER : 212225060005
# EXPERIMENT NO. 4
## ADVANCED PROMPT ENGINEERING TECHNIQUES

### AIM

To generate and execute prompts using different advanced prompt engineering techniques, namely Zero-shot Prompting, Few-shot Prompting, Chain of Thought, Persona Pattern, Reverse Prompting, Graph Prompting, and Active Prompting. To compare the generated responses using different AI tools and evaluate their performance based on Reasoning, Correctness, and Token Usage.

### USE CASE: SMART IRRIGATION SYSTEM

### 1. INTRODUCTION

Smart Irrigation is an automated agricultural system that uses IoT sensors, artificial intelligence, and embedded controllers to monitor soil moisture, temperature, and environmental conditions.

The system automatically controls water pumps and irrigation valves based on the moisture level of the soil. It helps farmers reduce water wastage, improve crop growth, and increase agricultural productivity.

**Main Objectives:**

- Monitor soil moisture levels in real time.
- Automatically control water pumps.
- Reduce unnecessary water consumption.
- Improve crop productivity.
- Provide remote monitoring through mobile applications.
- Optimize irrigation based on environmental conditions.

---

### 2. IMPLEMENTATION OF PROMPT ENGINEERING TECHNIQUES

### A. ZERO-SHOT PROMPTING

**Definition:**

Zero-shot prompting is a technique in which an AI model is given a task without providing any examples. The model generates an answer based on its existing knowledge and understanding.

**Prompt:**

"Design a smart irrigation system using IoT sensors and embedded controllers. Explain how soil moisture sensors, temperature sensors, microcontrollers, and water pumps work together to automate irrigation. Describe the system architecture, working principle, and advantages in reducing water consumption."

**Expected Output:**

The AI generates a smart irrigation system design containing:
- Soil moisture sensors to measure water content.
- Temperature sensors to monitor environmental conditions.
- ESP32 or Arduino as the main controller.
- Water pumps and valves for automatic irrigation.
- IoT connectivity for remote monitoring.
- Automatic watering when soil moisture falls below a predefined threshold.

**Evaluation:**

The model should provide a correct system design without requiring examples.

---

### B. FEW-SHOT PROMPTING

**Definition:**

Few-shot prompting provides a small number of examples to the AI model before asking it to perform a similar task. This helps the model understand the expected pattern and format.

**Prompt:**

"Consider the following examples:

Example 1:
Input: Soil moisture = 20%
Output: Soil is dry. Turn ON the water pump.

Example 2:
Input: Soil moisture = 80%
Output: Soil has sufficient moisture. Turn OFF the water pump.

Example 3:
Input: Soil moisture = 45%
Output: Soil moisture is moderate. Monitor the condition before activating irrigation.

Now perform the same task for the following readings:

1. Soil moisture = 15%
2. Soil moisture = 65%
3. Soil moisture = 90%

Generate the appropriate irrigation decision for each reading."

**Expected Output:**

1. 15% – Soil is dry. Turn ON the water pump.
2. 65% – Soil has sufficient moisture for the assumed threshold. Keep the pump OFF.
3. 90% – Soil is sufficiently wet. Keep the pump OFF.

**Evaluation:**

The model should follow the given examples and generate consistent irrigation decisions.

---

### C. CHAIN OF THOUGHT PROMPTING

**Definition:**

Chain of Thought prompting encourages an AI model to break a complex problem into smaller logical steps before providing its final answer.

**Prompt:**

"Consider a smart irrigation system where the soil moisture level is 18%, the temperature is 38°C, and the predefined minimum soil moisture threshold is 30%.

Analyze the situation step by step. Consider the soil moisture level, temperature, water requirements, and pump operation. Determine whether irrigation is required and provide the final control decision with a brief explanation of the important reasoning."

**Expected Output:**

1. Read the soil moisture sensor value.
2. Compare the moisture level with the predefined threshold.
3. Identify that 18% is below the 30% threshold.
4. Consider the high temperature as an additional environmental factor.
5. Determine that irrigation is required.
6. Send a control signal to activate the water pump.
7. Continue monitoring the soil moisture level.

**Final Decision:** Turn ON the water pump until the required moisture level is reached.

**Evaluation:**

The model should provide a logically structured explanation and an appropriate irrigation decision.

---

### D. PERSONA PATTERN

**Definition:**

Persona prompting assigns a specific role or identity to the AI model so that it responds from the perspective of an expert in a particular field.

**Prompt:**

"Act as an experienced agricultural IoT engineer specializing in smart farming and embedded systems.

Design an intelligent irrigation system for a farm using ESP32, soil moisture sensors, temperature sensors, water pumps, and IoT connectivity.

Explain the hardware requirements, software architecture, sensor integration, automatic pump control, and safety measures. Suggest practical methods to reduce water wastage and improve irrigation efficiency."

**Expected Output:**

The AI responds as an agricultural IoT engineer and provides:
- Hardware and software requirements.
- Sensor interfacing methods.
- ESP32-based control architecture.
- Automatic irrigation algorithms.
- Mobile application integration.
- Safety and maintenance recommendations.

**Evaluation:**

The model should provide technically accurate information using an engineering-oriented approach.

---

### E. REVERSE PROMPTING

**Definition:**

Reverse prompting is a technique in which the AI is asked to identify the information required to solve a problem or construct a suitable prompt. It can ask questions to understand the user's requirements before generating the final solution.

**Prompt:**

"I want to develop a smart irrigation system for a small agricultural farm, but I have not finalized its technical requirements.

Act as an IoT system designer. First, ask me the important questions needed to design the system, including farm size, crop type, soil type, water source, sensor requirements, power supply, budget, and connectivity.

After collecting the answers, formulate a complete engineering prompt and propose a suitable smart irrigation system design."

**Expected Output:**

The AI generates relevant questions such as:

1. What is the total area of the farm?
2. Which crops are cultivated?
3. What type of soil is present?
4. What is the available water source?
5. Which microcontroller should be used?
6. Is Wi-Fi connectivity available?
7. What is the project budget?

After receiving the answers, the AI prepares a customized system design and implementation plan.

**Evaluation:**

The model should identify missing requirements and generate a suitable prompt based on the collected information.

---

### F. GRAPH PROMPTING

**Definition:**

Graph prompting represents information through interconnected nodes and relationships. It helps AI understand the relationships between different components of a system and their flow of operations.

**Prompt:**

"Represent the working architecture of a smart irrigation system using a directed graph.

Include the following components as nodes:

- Soil Moisture Sensor
- Temperature Sensor
- ESP32 Microcontroller
- Decision-Making Algorithm
- Water Pump
- Irrigation Valve
- IoT Cloud Platform
- Mobile Application

Show the connections and direction of data flow between the components. Explain how sensor readings reach the controller, how irrigation decisions are made, and how users monitor the system remotely.

Generate the graph using Mermaid flowchart syntax."

**Expected Output:**

The AI generates a connected system architecture:

Soil Moisture Sensor → ESP32 → Decision-Making Algorithm → Water Pump → Irrigation Valve.

Temperature Sensor → ESP32.

ESP32 → IoT Cloud Platform → Mobile Application.

The graph illustrates the flow of sensor data, control signals, and monitoring information.

**Evaluation:**

The model should correctly identify the components and establish meaningful connections between them.

---

### G. ACTIVE PROMPTING

**Definition:**

Active prompting is a technique in which the AI identifies uncertain or missing information and actively requests additional details to improve the accuracy of its response.

**Prompt:**

"Develop an intelligent smart irrigation system for agricultural applications.

Before generating the final system design, identify any missing or uncertain requirements that could affect the solution.

Ask me the most important questions about soil moisture thresholds, crop water requirements, farm area, sensor accuracy, water availability, power supply, and communication technology.

Prioritize the questions that have the greatest impact on system performance. After receiving my answers, generate an optimized irrigation design with hardware selection, control logic, and implementation steps."

**Expected Output:**

The AI identifies important uncertainties and asks prioritized questions.

For example:

1. What is the crop type and its required soil moisture range?
2. What is the size of the agricultural land?
3. What is the accuracy of the available moisture sensor?
4. Is the water supply continuous or limited?
5. Is the system powered by electricity or solar energy?

Based on the answers, the AI generates an improved smart irrigation system design.

**Evaluation:**

The model should identify important uncertainties, ask relevant questions, and improve its final response using the additional information.

---

### 3. COMPARISON OF AI TOOLS

The following AI tools can be used to execute and compare all seven prompts:

1. ChatGPT
2. Google Gemini
3. Microsoft Copilot

The same prompts should be entered into each AI tool to maintain a fair comparison.

### 4. EVALUATION METHOD – RUBRIC-BASED EVALUATION

The performance of the AI models is evaluated using three parameters:

**1. Reasoning:** Measures the logical explanation and problem-solving ability of the AI model.

**2. Correctness:** Measures the technical accuracy and relevance of the generated output.

**3. Token Usage:** Measures the number of tokens consumed to generate the response. Lower token usage is preferred when the output quality is comparable.



### 6. RESULT AND DISCUSSION

The seven advanced prompt engineering techniques were studied and applied to the Smart Irrigation System engineering use case.

- Zero-shot prompting generated a solution without examples.
- Few-shot prompting generated outputs by following sample input-output patterns.
- Chain of Thought prompting provided structured problem-solving explanations.
- Persona prompting generated responses from the perspective of an IoT engineer.
- Reverse prompting identified the requirements needed to formulate a suitable solution.
- Graph prompting represented the system architecture and relationships between components.
- Active prompting identified missing information and requested clarification to improve the solution.

The generated outputs can be compared across ChatGPT, Google Gemini, and Microsoft Copilot using a rubric-based evaluation method.

**Final Result:** The various advanced prompt engineering techniques were successfully implemented for the Smart Irrigation System use case. Their performance can be evaluated and compared based on reasoning ability, correctness, and token usage.
