# 🛡️ AI SOC Copilot – LLM-powered Security Incident Analysis & Threat Triage

An AI-powered Security Operations Center (SOC) Copilot designed to assist security analysts in investigating cybersecurity incidents efficiently. The application automates security log analysis, identifies potential threats, extracts Indicators of Compromise (IOCs), maps attacker techniques to the MITRE ATT&CK framework, and generates comprehensive incident reports using Google's Gemini AI.

---

## 📌 Features

- 🔐 Secure user authentication and login
- 📂 Upload and validate security log files
- 🤖 AI-powered incident analysis using Google Gemini
- 🚨 Automated threat severity classification
- 🔍 Indicator of Compromise (IOC) extraction
- 🛡️ MITRE ATT&CK technique mapping
- 📝 AI-generated incident summaries
- 💡 Recommended remediation actions
- 📊 Interactive SOC dashboard
- 📄 Exportable incident reports

---

## 🏗️ System Workflow

1. User logs into the application.
2. Security log file is uploaded through the dashboard.
3. Backend validates and parses the uploaded logs.
4. Parsed events are processed using Google's Gemini AI.
5. The AI:
   - Identifies suspicious activities
   - Extracts Indicators of Compromise (IOCs)
   - Maps techniques to the MITRE ATT&CK framework
   - Generates an incident summary
   - Recommends remediation actions
6. Results are displayed on the dashboard and can be exported as an incident report.

---

## 🛠️ Tech Stack

### Backend
- Python
- FastAPI
- Google Gemini API
- REST APIs

### Frontend
- Streamlit

### Data Processing
- Pandas

### Version Control
- Git
- GitHub

---

## 📁 Project Structure

```
SOC-Copilot-AI/
│
├── backend/
│   ├── api/
│   ├── services/
│   ├── models/
│   └── utils/
│
├── frontend/
│
├── docs/
│
├── README.md
└── requirements.txt
```

---

## 🚀 Key Capabilities

- AI-assisted security log analysis
- Automated incident triage
- Threat severity assessment
- IOC extraction
- MITRE ATT&CK mapping
- Security incident reporting
- Analyst decision support

---

## 📸 Application Overview

The application provides:

- SOC Dashboard
- Security Log Upload
- AI Incident Summary
- IOC Extraction
- MITRE ATT&CK Mapping
- Threat Severity
- Remediation Recommendations
- Exportable Incident Reports

---

## 🎯 Future Enhancements

- Multi-log correlation
- Live SIEM integration
- Support for additional LLMs
- Role-Based Access Control (RBAC)
- Threat intelligence feed integration
- Interactive threat timelines
- Real-time alerting

---


## 📄 License

This project was developed as part of an academic/industrial cybersecurity project for learning and demonstration purposes.
