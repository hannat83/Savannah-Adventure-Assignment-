# 🐘 Savannah Tracker Report: Precision Prompting Challenge

## 📍 Overview
This project presents a redesigned set of AI prompts for AfyaTech, a Nairobi-based health tech startup building an SMS-based maternal health assistant for rural Kenya and Uganda.

The goal is to transform generic, urban-biased AI outputs into **context-aware, culturally relevant, and actionable guidance** for expectant mothers in low-resource settings.

---

## 🎯 Problem Statement
Initial AI prompts produced:
- Urban-centric nutrition advice (e.g., unavailable foods)
- Generic appointment reminders
- Panic-inducing emergency responses

These failures ignored:
- Local diets (matooke, ugali, beans)
- Long travel distances to clinics (>5km)
- Community Health Worker (CHW) systems
- Financial constraints (e.g., transport costs)

---

## 🧠 Approach
This project applies structured prompting frameworks:

### AIM Framework
- **Actor** – Defines AI role  
- **Intent** – Defines objective  
- **Mode** – Defines response format  

### MAP Framework
- **Model** – Sets constraints  
- **Action** – Defines required output  
- **Persona** – Defines target user  

### Additional Techniques
- **Chain-of-Thought** → Enables step-by-step reasoning  
- **Verifier Pattern** → Forces clarification before critical advice  
- **OCEAN Framework** → Ensures data accuracy and validation  

---

## 📂 Repository Structure
afya-ai-prompts/ │── README.md │ │── prompts/ │   ├── nutrition.md │   ├── reminders.md │   └── triage.md │ │── docs/ │   └── frameworks.md
---

## ✍️ Rewritten Prompts

### 🥗 Nutrition Advice
Localized dietary recommendations using:
- Matooke, ugali, beans, sukuma wiki
- Affordable and accessible food options

👉 See: `prompts/nutrition.md`

---

### 📅 Appointment Reminders
Context-aware reminders including:
- Travel time (>5km assumption)
- Clinic hours
- Community Health Worker (CHW) support

👉 See: `prompts/reminders.md`

---

### 🚨 Emergency Triage
Safety-focused triage using:
- Clarifying questions first (Verifier Pattern)
- Step-by-step reasoning (Chain-of-Thought)
- Tiered care guidance (home care → CHW → clinic)

👉 See: `prompts/triage.md`

---

## 🔍 Key Improvements
- ✅ Reduced hallucinations through local constraints  
- ✅ Improved cultural and economic relevance  
- ✅ Safer triage responses (less panic, more clarity)  
- ✅ Actionable outputs tailored to rural realities  

---

## 🌍 Impact
These prompt improvements enable AI systems to:
- Provide **usable**, not just correct, health advice  
- Increase **antenatal visit attendance**  
- Support **community-based healthcare delivery**  
- Build **trust** with underserved populations  

---

## 💭 Reflection
This project demonstrates that AI in healthcare must go beyond correctness to contextual relevance. In rural East Africa, factors such as cost, distance, and cultural norms shape whether advice is actionable. By applying AIM, MAP, and reasoning frameworks, AI becomes a practical support tool rather than a generic information source. This shift is critical in maternal health, where timely and realistic guidance can directly impact outcomes. AI should augment—not replace—community health systems, ensuring recommendations remain grounded in real-world constraints.

---

## 🚀 Future Work
- Integrate prompts into SMS/USSD systems  
- Add multilingual support (Swahili, Luganda)  
- Develop prompt testing and evaluation datasets  
- Connect with real-time health system data  

---

## 👤 Author
AI Strategy Lead (Assignment Submission)  
AfyaTech Simulation Project

---
