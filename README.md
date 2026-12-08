

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

# Aim:
To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 


## AI TOOLS REQUIRED

- ChatGPT

---

## 1. PROJECT TITLE

**IoT-Based Smart Irrigation System Using ESP8266 and Blynk**

## 2. PROBLEM STATEMENT

In traditional irrigation systems, farmers need to manually check the soil moisture and switch the water pump ON or OFF. This requires more time and may lead to water wastage.

To solve this problem, an IoT-based smart irrigation system is developed using an ESP8266 NodeMCU, soil moisture sensor, DHT11 sensor and water pump.

The system monitors soil moisture and environmental conditions. When the soil becomes dry, the water pump automatically turns ON. When sufficient moisture is detected, the pump turns OFF.

The Blynk application is used to monitor sensor readings and control the pump remotely through a mobile phone.

## 3. SELECTED ENGINEERING SCENARIO

**Scenario:** Automatic monitoring and control of soil moisture using IoT.

The main objectives are:

- Measures soil moisture continuously.
- Monitors temperature and humidity.
- Automatically controls the water pump.
- Allows manual pump control through Blynk.
- Reduces unnecessary water usage.
- Provides real-time monitoring through a mobile application.

---

## 4. BASE PROMPT (NAÏVE PROMPT)

**Prompt:**

"Suggest a method to develop an IoT-based smart irrigation system."

### ChatGPT Response:

An IoT-based smart irrigation system can be developed using an ESP8266 microcontroller, soil moisture sensor and water pump. The soil moisture sensor measures the water content in the soil. When the soil becomes dry, the ESP8266 activates the water pump through a relay. When the soil reaches the required moisture level, the pump is switched OFF. A mobile application such as Blynk can be used to monitor the sensor readings and control the pump remotely. This system helps farmers save water and reduce manual work.

---

## 5. IMPROVED PROMPTS USING DIFFERENT PROMPTING TECHNIQUES

### Technique 1 – Role-Based Prompting

**Prompt:**

"Act as an IoT engineer. Explain how to design an automatic irrigation system using ESP8266, soil moisture sensor, DHT11 sensor, relay module and water pump. Explain the working process and how each component helps in the system."

**ChatGPT Response:**

An IoT-based smart irrigation system can be designed using an ESP8266 NodeMCU as the main controller.

1. The soil moisture sensor measures the moisture level in the soil.
2. The DHT11 sensor measures temperature and humidity.
3. The ESP8266 collects the sensor readings and processes the data.
4. When the soil becomes dry, the ESP8266 sends a signal to the relay module.
5. The relay switches ON the water pump.
6. When the required moisture level is reached, the pump switches OFF.
7. Blynk is used to display sensor readings and provide remote pump control.

This system reduces manual work and helps in efficient water management.

### Technique 2 – Context-Based Prompting

**Prompt:**

"I am a third-year ECE student developing an IoT-based smart irrigation system. My project uses an ESP8266 NodeMCU, soil moisture sensor, DHT11 sensor, 3V relay module, separate 5V water pump supply and Blynk mobile application. Explain how to connect and operate these components. Also explain how automatic and manual pump control can be implemented."

**ChatGPT Response:**

The ESP8266 NodeMCU acts as the main controller of the irrigation system.

- Connect the soil moisture sensor output to the A0 analog input.
- Connect the DHT11 data pin to a suitable digital GPIO pin.
- Connect the relay input to another GPIO pin, such as D1.
- Connect the relay contacts in series with the separate 5V pump supply and pump.
- Use a common ground between the ESP8266 and the relay control circuit where required.
- Do not power the pump directly from the ESP8266.

For automatic operation, the ESP8266 reads the soil moisture value. If the soil becomes dry, the relay activates the pump. When the soil becomes sufficiently wet, the pump is turned OFF.

For manual operation, a virtual button in the Blynk application can control the pump remotely.

The Blynk application can also display soil moisture, temperature and humidity readings.

### Technique 3 – Step-by-Step Prompting

**Prompt:**

"Explain the development of an IoT-based smart irrigation system using ESP8266 in a step-by-step manner. Include sensor connections, data collection, moisture threshold comparison, relay operation, pump control and Blynk monitoring."

**ChatGPT Response:**

The system can be developed using the following steps:

**Step 1:** Connect the soil moisture sensor to the ESP8266 and read its analog output.

**Step 2:** Connect the DHT11 sensor to measure temperature and humidity.

**Step 3:** Program the ESP8266 using Arduino IDE.

**Step 4:** Set a suitable soil moisture threshold based on sensor calibration.

**Step 5:** Compare the measured soil moisture value with the threshold.

**Step 6:** If the soil is dry, activate the relay and turn ON the pump.

**Step 7:** If the soil has sufficient moisture, deactivate the relay and turn OFF the pump.

**Step 8:** Connect the ESP8266 to Wi-Fi and configure the Blynk application.

**Step 9:** Display sensor readings and provide a manual pump control button.

This process provides automatic irrigation with remote monitoring.

### Technique 4 – Constraint-Based Prompting

**Prompt:**

"Design a low-cost smart irrigation system using only ESP8266, soil moisture sensor, DHT11 sensor, 3V relay module and 5V water pump. Do not use an additional microcontroller or MOSFET. Explain the working process in simple English. The pump must use a separate power supply, and the system should support automatic and manual control."

**ChatGPT Response:**

A low-cost smart irrigation system can be developed using the ESP8266 as the main controller.

The soil moisture sensor is connected to the analog input of the ESP8266. The DHT11 sensor measures temperature and humidity. The relay module is connected to a digital output pin.

The system works as follows:

1. The ESP8266 continuously reads soil moisture.
2. A threshold value is used to identify dry soil.
3. When the soil is dry, the ESP8266 activates the relay.
4. The relay switches ON the pump using a separate 5V supply.
5. When the soil becomes sufficiently wet, the relay switches OFF the pump.
6. Blynk provides remote monitoring and manual pump control.

The pump must not be powered directly from the ESP8266. The relay contacts and power supply must be suitable for the pump's current requirements.

This design is simple, economical and suitable for a small-scale irrigation prototype.

### Technique 5 – Structured Output Prompting

**Prompt:**

"Act as an experienced IoT project developer. Suggest a solution for an IoT-based smart irrigation system using ESP8266, soil moisture sensor, DHT11, relay, water pump and Blynk. Present your answer under the following headings: Components, Connections, Working Principle, Automatic Control, Manual Control, Advantages and Safety Precautions. Use simple English."

**ChatGPT Response:**

**1. Components:**

- ESP8266 NodeMCU
- Soil moisture sensor
- DHT11 sensor
- Relay module
- 5V water pump
- Blynk mobile application

**2. Connections:**

The soil moisture sensor is connected to A0. The DHT11 sensor is connected to a digital GPIO pin. The relay input is connected to D1. The pump is connected through the relay contacts and a separate power supply.

**3. Working Principle:**

The soil moisture sensor measures the moisture content. The ESP8266 processes the reading and controls the pump through the relay.

**4. Automatic Control:**

The pump turns ON when the soil becomes dry and turns OFF when sufficient moisture is detected.

**5. Manual Control:**

The Blynk mobile application provides a button to control the pump manually.

**6. Advantages:**

- Saves water.
- Reduces manual work.
- Supports remote monitoring.
- Provides automatic irrigation.

**7. Safety Precautions:**

- Use a separate power supply for the pump.
- Check the relay current rating.
- Ensure proper wiring and insulation.
- Calibrate the moisture sensor before selecting the threshold.

---

## 6. COMPARISON AND EVALUATION TABLE

| Prompting Technique | Quality | Accuracy | Depth |
|---|---|---|---|
| Naïve Prompt | Basic explanation | General information | Low |
| Role-Based | More technical explanation | Good | Medium |
| Context-Based | Closely matches the actual project | High, with hardware verification | High |
| Step-by-Step | Easy to understand and implement | Good | High |
| Constraint-Based | Follows hardware limitations | Good | Medium |
| Structured Output | Well-organized information | Good | High |

## 7. DETAILED RESPONSE EVALUATION

| Evaluation Criteria | Naïve Prompt | Improved Prompts |
|---|---|---|
| Relevance | General irrigation solution | Project-specific solution |
| Accuracy | Basic technical details | More practical details |
| Completeness | Covers main idea only | Covers connections and control |
| Clarity | Simple but limited | Clear and organized |
| Feasibility | General suggestion | Considers actual hardware |
| Usefulness | Suitable for introduction | Useful for project development |

---

## 8. ANALYSIS AND OBSERVATIONS

The experiment shows that the quality of ChatGPT responses depends on how the prompt is written.

The naïve prompt gives a general explanation of the smart irrigation system. It explains the main concept but does not provide detailed hardware connections or control methods.

The role-based prompt gives a more technical explanation by asking ChatGPT to act as an IoT engineer.

The context-based prompt produces a more relevant answer because it includes the actual components used in the project.

The step-by-step prompt explains the development process in a systematic manner. It is useful for students who are beginners in IoT.

The constraint-based prompt helps ChatGPT follow the available hardware limitations and avoid suggesting unnecessary components.

The structured output prompt provides information under separate headings, making the response easier to understand and use in project documentation.

### Important Observations

1. Clear prompts generate more relevant responses.
2. Providing hardware details improves the usefulness of the output.
3. Step-by-step prompting makes technical procedures easier to follow.
4. Constraint-based prompting reduces unsuitable suggestions.
5. Structured prompts improve readability and organization.
6. AI-generated technical information must be checked before implementing it in real hardware.

---

## 9. FINAL SELECTED PROMPTING TECHNIQUE

**Selected Technique: Context-Based Prompting**

Context-based prompting is selected as the best technique for this project because it provides information about the actual hardware, available components and project requirements.

It helps ChatGPT generate solutions that are more relevant to the student's real engineering project.

The structured output technique can also be combined with context-based prompting to obtain well-organized results.

---

## 10. REFINED / FINAL PROMPT

"I am a third-year Electronics and Communication Engineering student developing an IoT-based smart irrigation system using ESP8266 NodeMCU, soil moisture sensor, DHT11 temperature and humidity sensor, 3V relay module, separate 5V water pump supply and Blynk mobile application.

Act as an experienced IoT engineer and help me improve this project.

Explain the complete working principle, hardware connections, sensor data collection, automatic pump control using a calibrated soil moisture threshold, manual pump control using Blynk and real-time sensor monitoring.

Also explain how to avoid unnecessary water usage, how to handle sensor errors and what safety precautions should be followed.

Do not suggest additional microcontrollers or MOSFETs. Do not power the pump directly from the ESP8266.

Present the answer under clear headings using simple English. Include practical suggestions that can be tested using the available hardware."

### Expected Final AI Output

The smart irrigation system uses ESP8266 to monitor soil moisture and control a water pump automatically.

The soil moisture sensor continuously measures the soil condition. The DHT11 sensor collects temperature and humidity data. The ESP8266 processes these readings and compares the moisture value with a calibrated threshold.

When the soil becomes dry, the ESP8266 activates the relay and switches ON the pump. When sufficient moisture is reached, the pump is switched OFF.

Blynk provides real-time monitoring and manual pump control through a mobile application.

The system can be improved by using separate ON and OFF thresholds, sensor calibration, pump operating time limits and error checking. A separate power supply is used for the pump to protect the ESP8266.

---

## 11. ENGINEERING VALIDATION

The AI-generated suggestions can be checked using the actual hardware setup.

| Test No. | Test Condition | Expected Result |
|---|---|---|
| 1 | Soil is dry | Pump should turn ON |
| 2 | Soil has sufficient moisture | Pump should turn OFF |
| 3 | Temperature changes | DHT11 should provide updated readings |
| 4 | Humidity changes | Updated humidity should appear |
| 5 | Manual ON button is pressed in Blynk | Pump should turn ON |
| 6 | Manual OFF button is pressed in Blynk | Pump should turn OFF |
| 7 | ESP8266 connects to Wi-Fi | Sensor data should be displayed in Blynk |
| 8 | Sensor is disconnected | Fault should be detected and pump should move to a safe state |

### Engineering Validation Notes

- The soil moisture threshold must be selected after testing the sensor in dry and wet soil.
- A threshold value of 600 can be used as an initial experimental value, but it must be calibrated for the actual sensor.
- The direction of the analog moisture reading depends on the sensor module.
- The ESP8266 and relay control circuit must have compatible voltage levels.
- The pump must use a separate suitable power supply.
- The relay contacts must support the pump's voltage and starting current.
- Automatic control should have priority over unsafe operating conditions, and manual control should not bypass safety protections.

**Note:** These are proposed validation tests and expected results. Actual hardware test results should be recorded after performing the experiments.

---

## 12. FINAL FINDINGS

From the experiment, the following findings were obtained:

1. A simple prompt provides only general information.
2. Role-based prompting improves technical explanations.
3. Context-based prompting produces more relevant project-specific answers.
4. Step-by-step prompting improves understanding of the implementation process.
5. Constraint-based prompting helps generate solutions according to available hardware.
6. Structured output prompting improves the presentation of technical information.
7. Combining context and structured output gives a useful result for engineering projects.

---

## 13. CONCLUSION

In this experiment, different prompting techniques were used to solve an engineering problem related to an IoT-based smart irrigation system.

The responses generated by ChatGPT were compared based on relevance, accuracy, completeness, clarity, feasibility and usefulness.

The results showed that improved prompts provide better and more detailed answers than simple prompts. Context-based prompting was found to be the most suitable technique because it considers the actual components and requirements of the project.

This experiment helped us understand the importance of prompt engineering in solving real-world engineering problems. It also showed that AI-generated solutions should be validated before practical implementation.

## RESULT

Thus, different prompting techniques were successfully applied and compared using the IoT-Based Smart Irrigation System engineering problem. Context-based prompting produced the most relevant and useful response for the selected project.
