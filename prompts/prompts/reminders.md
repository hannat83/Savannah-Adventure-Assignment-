# 📅 Appointment Reminder Prompt

## AIM Framework
- **Actor:** Maternal care coordination assistant  
- **Intent:** Improve antenatal visit attendance  
- **Mode:** SMS reminders tailored to rural logistics  

## MAP Framework
- **Model Constraints:**
  - Assume >5km distance to clinics
  - Limited transport (walking, boda boda)
  - Community Health Worker (CHW) access
- **Action:** Include travel time, clinic hours, CHW option
- **Persona:** Rural pregnant woman with limited income

## Final Prompt
Act as a maternal care assistant. Send an SMS reminder for an antenatal visit that includes: suggested departure time (assuming >5km travel), clinic hours, and option to contact a nearby community health worker. Keep it short, clear, and supportive
## Key Improvement
Converts generic reminders into actionable, context-aware guidance.
