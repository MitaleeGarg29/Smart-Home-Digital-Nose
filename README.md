# Smart-Home-Digital-Nose

### AI-Driven Olfactory Recognition for Touchless Automation

## 💡 Project Overview
This project explores the intersection of **IoT** and **Machine Learning** by developing an "Artificial Nose" capable of identifying individuals based on their unique scent profiles (perfumes). By leveraging the **Bosch BME688** gas sensor, the system enables a privacy-first, touchless smart home automation—triggering personalized environments without the need for cameras or microphones.

---

## 📸 Hardware & Setup
To identify scents, I utilized the **Bosch BME688 development kit**. This sensor measures gas resistance ($\Omega$) across various temperature cycles to create a unique chemical fingerprint for volatile organic compounds (VOCs).

<img src="assets/sensor_setup.png" alt="Bosch BME688 Sensor Setup" width="500">
*Figure 1: The Bosch BME688 sensor integrated for real-time gas sampling.*

---

## 🧠 Model Training & Performance
The model was trained by collecting specimens of different perfumes and essential oils. By analyzing raw resistance data, I established clear classification clusters for each identity.

### Scent Signature Analysis
<img src="assets/result_graph.png" alt="Gas Resistance Graph" width="600">
*Figure 2: Visualization of gas resistance ($\Omega$) variance between different scent profiles.*

### Confusion Matrix & Accuracy
To validate the model, I generated a Confusion Matrix to track True Positives and False Positives across scent classes.

<img src="assets/confusion_matrix.png" alt="Confusion Matrix" width="500">
*Figure 3: Model performance across User A, User B, and Neutral Air classes.*

---

## 📱 Frontend & User Experience
I developed a **Customer Dashboard** (Frontend App) that allows users to visualize how the home environment reacts to their presence in real-time.

### Features:
* **Real-Time Status:** Displays which user is currently "smelled" by the sensor.
* **Active Settings:** Shows current adjustments for lighting (Color/Intensity), Music (Playlists), and Temperature.
* **History Log:** Tracks when different users entered the room.

<img src="assets/frontend.png" alt="Customer Dashboard Frontend" width="600">
*Figure 4: Interface of the Frontend App showing personalized smart home settings.*

### 🤝 Multi-User Conflict Resolution (Compromise Logic)
A key feature of the system is the **Smart Compromise Algorithm**. When the sensor detects multiple registered users in the room simultaneously:
1.  **Climate:** Averages the preferred temperatures of all detected users for optimal comfort.
2.  **Lighting:** Selects a neutral color palette that satisfies both user preferences.
3.  **Music:** Creates a shared "Conflict-Free" playlist based on overlapping genres.

---

## 📂 Repository Structure
```text
Smart-Home-Digital-Nose-AI/
├── data/           # Sample raw gas resistance logs from specimen testing
├── models/         # Exported configuration files from BME AI Studio
├── assets/         # Images, Confusion Matrix, and graphs (sensor_setup.png, result_graph.png, confusion_matrix.png, frontend.png)
└── notebooks/      # Python scripts for data visualizationeering | M.Sc. TU Darmstadt
