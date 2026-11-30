# Capstone: AI-Based Threat Detection and Prevention System

Hi! This folder has my capstone design report. The task was to design an AI-powered security system for a mid-sized company, and this is what I came up with.

## What's inside

- `Capstone_AI_Threat_Detection_Report.docx` – the full report (editable version)
- `Capstone_AI_Threat_Detection_Report.pdf` – the same report, ready to read or submit
- `README.md` – this file

## What the report covers

I imagined a company with roughly 1,000–3,000 employees and a small security team, and asked: what would actually help them catch attacks without drowning in alerts?

1. **Executive Summary** – what the system is for and the big decisions behind it.
2. **Threat Model** – the five threats I chose to focus on (ransomware, phishing/BEC, stolen credentials, lateral movement, and data theft) and why.
3. **System Architecture** – how data flows from collection to features, models, alerts and response.
4. **Detection Strategy and Features** – a worked example (a stolen account that ends in ransomware) and the signals the models would learn from.
5. **Adversarial Attacks** – how attackers could try to fool the system, and how I'd defend against it.
6. **Explainable AI** – how I'd explain an alert to a manager with no technical background.
7. **Ethics and Privacy** – the worry about monitoring employees, and how to keep it fair and respectful.
8. **Conclusion** – a short wrap-up and ideas for future work.

## A few things worth knowing

- The report is a design, not working code. Nothing here needs to be installed or run.
- Tool and dataset names (Kafka, XGBoost, SHAP, CIC-IDS2017 and so on) are examples of what could be used, not strict requirements.
- The alert example in section 6 uses made-up names and numbers, just to show the idea.
- Please double-check the report against your assignment brief. My copy of the instructions was cut off after section 3, so any extra required sections may need adding.

## How to open it

Just open the `.docx` in Word, Google Docs or LibreOffice, or the `.pdf` in any PDF reader. 

Thanks for reading!
