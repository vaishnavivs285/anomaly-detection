
# 🧠 Stress Detection using Anomaly Detection

## 📌 Project Overview
This project implements a **stress detection system using anomaly detection** on environmental and behavioral data such as **humidity, temperature, and step count**.

Instead of treating stress detection as a supervised classification problem, the system first learns **normal behavior patterns** and then identifies **stressful situations as anomalies (deviations)** from this baseline.

This reflects real-world conditions where stress labels are subjective, inconsistent, or unavailable.

---

## 📊 Dataset Information

### Dataset Name
**Stress Level Detection Dataset (Kaggle)**

### Description
The dataset contains environmental and activity-based measurements collected to study stress patterns under different conditions.

Each row represents a snapshot of sensor readings at a given moment.

### Features
- Humidity  
- Temperature  
- Step Count  

### Target (used only for evaluation)
- Stress Level  
  - 0 → Low / Normal  
  - 1 → Medium  
  - 2 → High  

### Why This Dataset Was Used
- Simple and beginner-friendly
- Clean CSV format
- No medical sensors required
- Focus on behavioral & environmental stress
- Ideal for understanding anomaly detection concepts

⚠️ Stress labels are **not used during training**.

---

## ❓ Why Anomaly Detection?

Stress is personal, subjective, and often unlabeled.  
Anomaly detection works by learning **normal baseline behavior** and flagging deviations.

This makes it more realistic than traditional classification approaches.

---

## 🔁 Project Flow

1. Load and explore data  
2. Select numerical features  
3. Scale features using StandardScaler  
4. Train models on normal data only  
5. Generate anomaly scores  
6. Apply threshold to detect stress  
7. Evaluate using labels (optional)

---

## 🧠 Key Design Decisions
- Stress treated as deviation, not a class
- Training restricted to normal data
- Labels ignored during training
- Threshold-based decision logic

---

## 👥 Who Benefits?
-👥 WHO IS BENEFITING FROM THIS PROJECT?
1️⃣ Individuals (End Users)

People who want to understand their own stress patterns.

How they benefit:

Identify situations where stress spikes

Understand impact of environment (heat, humidity, activity)

Improve daily routines (sleep, work breaks, exercise)

Example decision:

“I get stressed in hot + low activity conditions → I should take breaks or change environment.”

-Organizations / Workplaces

Companies that care about employee well-being.

How they benefit:

Detect stressful working conditions

Monitor environmental impact on employees

Reduce burnout and productivity loss

Example decision:

“High stress anomalies appear in afternoon hours → adjust workload or workspace conditions.”

-3️⃣ Wellness & Mental Health Applications (Non-Clinical)

Apps that provide stress awareness, not diagnosis.

How they benefit:

Continuous monitoring without manual labeling

Personalized stress detection

Early warning system

Example decision:

“User shows abnormal stress patterns → suggest relaxation or break.

WHAT DECISIONS CAN BE MADE USING THIS PROJECT?
🧠 1️⃣ Early Stress Detection

The system flags unusual patterns early, before stress becomes severe.

Decision:

Trigger a break, rest, or relaxation suggestion.

-Environmental Adjustment Decisions

Understand how environment contributes to stress.

Decision:

Improve ventilation

Control temperature/humidity

Reduce noise

-Behavioral Pattern Monitoring

Track when stress anomalies occur.

Decision:

Modify schedule, workload, or activity timing.

-Preventive Wellness Decisions

Instead of reacting to burnout, act before it happens.

Decision:

Recommend lifestyle changes based on recurring anomalies

-Alerting & Monitoring Systems

Use anomaly scores as warning signals.

Decision:

Set thresholds → notify user or system automatically.

---

## 🌟 Project Value
- Label-independent
- Scalable
- Low-cost
- Interview-ready
- Realistic ML use case

---

## 🛠️ Technologies
Python, Pandas, NumPy, Scikit-learn, Matplotlib

---

## 🚀 Future Scope
- Time-series modeling
- Autoencoders
- Personalized baselines
