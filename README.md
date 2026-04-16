# Smart-Home-Digital-Nose

### AI-Driven Olfactory Recognition for Touchless Automation

## 💡 Project Overview
This project explores the intersection of **IoT** and **Machine Learning** by developing an "Artificial Nose" capable of identifying individuals based on their unique scent profiles (perfumes). By leveraging the **Bosch BME688** gas sensor, the system enables a privacy-first, touchless smart home automation—triggering personalized environments without the need for cameras or microphones.

---

## 📸 Hardware & Setup
To identify scents, I utilized the Bosch BME688 development kit. This sensor doesn't just "smell"; it measures gas resistance across various temperature cycles to create a unique chemical fingerprint.

![Bosch BME688 Sensor Setup](assets/BME Sensor.png)
*Figure 1: The Bosch BME688 sensor integrated for real-time gas sampling.*

---

## 🚀 How it Works
1.  **Olfactory Sensing:** The BME688 sensor detects Volatile Organic Compounds (VOCs) at the part-per-billion (ppb) level.
2.  **Scent Fingerprinting:** Specific "scent signatures" are created by analyzing gas resistance patterns across multiple temperature cycles.
3.  **Neural Classification:** The **BME AI Studio** processes these patterns to classify the scent into pre-defined user profiles.
4.  **Automation Trigger:** Upon high-probability classification, the system sends a signal to a smart home hub via BLE to adjust lighting or climate.

---

## 🧠 Model Training & Results
The model was trained by collecting specimens of different perfumes and essential oils. By analyzing the raw resistance data, I established clear clusters for each "identity."

### Scent Signature Visualization
![Gas Resistance Graph](assets/Confusion Matrix.png)
*Figure 2: Confusion Matrix.*

### 📉 Performance Comparison
The model demonstrates high accuracy in distinguishing between registered users and ambient air.

| Scent Category | Detection Probability | Environmental Stability | Automation Trigger |
| :--- | :--- | :--- | :--- |
| **User A (Perfume 1)** | 94% | High | Light/Music |
| **User B (Perfume 2)** | 91% | Medium | Climate Control |
| **Neutral Air** | 99% | High | None (Standby) |

---

## 📂 Repository Structure
* **`data/`**: Sample raw gas resistance logs from specimen testing.
* **`models/`**: Exported configuration files from BME AI Studio.
* **`assets/`**: Images and graphs used in this documentation.
* **`notebooks/`**: Python scripts for data visualization.

## 🎓 Project Context
This project was developed as part of a technical showcase for **Data Science 2**, demonstrating the practical application of the **BME688** sensor in the future of smart living.

---
**Author:** [Mitalee Garg](https://www.linkedin.com/in/mitaleegarg)  
**Specialization:** AI/ML Engineering | M.Sc. TU Darmstadt
