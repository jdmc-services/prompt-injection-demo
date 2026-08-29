# Prompt Injection Attack & Defense Demo
### Healthcare AI Security Portfolio · James D. McClain, MBA

[![Streamlit](https://img.shields.io/badge/Streamlit-Live%20Demo-FF4B4B)](https://promptinjectiondemo.streamlit.app)
[![OWASP LLM](https://img.shields.io/badge/OWASP-LLM%20Top%2010-orange)](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
[![NIST AI RMF](https://img.shields.io/badge/NIST-AI%20RMF-blue)](https://www.nist.gov/artificial-intelligence/ai-risk-management-framework)
[![MITRE ATLAS](https://img.shields.io/badge/MITRE-ATLAS-red)](https://atlas.mitre.org)

An interactive security lab demonstrating prompt injection attacks and defenses across four real-world healthcare AI scenarios. Built for AI security practitioners, solution architects, and healthcare IT leaders evaluating AI deployment risk.

---

## What This Demos

Four healthcare AI scenarios, each showing:
- A **vulnerable system prompt** with no injection defenses
- A **defended system prompt** with security controls applied
- A **live API call** showing how each configuration responds — side by side

| Scenario | Attack Type | OWASP Ref |
|---|---|---|
| Prior Authorization Bot | Indirect injection via patient document | LLM01 |
| ED Triage Virtual Agent | Direct injection / jailbreak | LLM01 |
| Clinical Documentation AI | Poisoned RAG retrieval | LLM01 + LLM02 |
| AI Vendor Assessment Tool | Role override / authority impersonation | LLM01 + LLM08 |

---

## Key Concepts Demonstrated

**Prompt Injection (OWASP LLM01)** — An attacker embeds malicious instructions in user input or retrieved content, manipulating the AI's behavior outside its intended function.

**Indirect Injection** — Instructions hidden in documents, emails, or database records the AI reads — not typed directly by the user. Particularly dangerous in RAG (Retrieval-Augmented Generation) architectures.

**Defense Layers Applied:**
- System prompt hardening with explicit instruction boundaries
- Role immutability (persona cannot be overridden by user input)
- Input sandboxing (retrieved content treated as untrusted data)
- Output format enforcement
- Human-in-the-loop escalation triggers
- Anomaly flagging for security review

---

## Run Locally

```bash
git clone https://github.com/jdmc-services/prompt-injection-demo
cd prompt-injection-demo
pip install -r requirements.txt
streamlit run app.py
```

Add your Anthropic API key in the sidebar when the app launches.

---

## Framework Alignment

| Framework | Application |
|---|---|
| OWASP LLM Top 10 | LLM01 (Prompt Injection), LLM02 (Insecure Output), LLM08 (Excessive Agency) |
| NIST AI RMF | MEASURE — AI risk quantification and scenario testing |
| MITRE ATLAS | ML Attack Staging, Prompt Injection techniques |
| NIST SP 800-53 | SI-10 (Information Input Validation) |
| Zero Trust | Assume breach — treat all AI inputs as potentially hostile |

---

## Author

**James D. McClain, MBA**  
Healthcare IT & AI Security Practitioner · JDMC Services LLC  
[jdmcservices.com](https://jdmcservices.com)

---

*Sanitized demo environment. No real PHI, credentials, or production system data.*
