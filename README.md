# Prompt Injection Attack & Defense Demo
### Healthcare AI Security Portfolio · James D. McClain, MBA

[![Streamlit](https://img.shields.io/badge/Streamlit-Live%20Demo-FF4B4B)](https://promptinjectiondemo.streamlit.app)
[![OWASP LLM](https://img.shields.io/badge/OWASP-LLM%20Top%2010-orange)](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
[![NIST AI RMF](https://img.shields.io/badge/NIST-AI%20RMF-blue)](https://www.nist.gov/artificial-intelligence/ai-risk-management-framework)
[![MITRE ATLAS](https://img.shields.io/badge/MITRE-ATLAS-red)](https://atlas.mitre.org)

An interactive security lab demonstrating prompt injection attacks and defenses across four fictional healthcare-inspired AI scenarios. Built for AI security practitioners, solution architects, and healthcare IT leaders evaluating AI deployment risk.

---

## Start here

**Audience:** AI security learners, architects and technology leaders. **Status:** Educational interface using fictional healthcare-inspired scenarios and an external AI service.

1. Open the live demo using the badge above, or follow Run Locally below.
2. Read the external-processing notice before submitting fictional input.
3. Record the exact prompts, inputs and actual responses. Do not enter real records or secrets.

**Comparison limitation:** The current application sends attack input to the vulnerable prompt and clean input to the defended prompt. Both variables differ, so the side-by-side display is not a controlled test of defense effectiveness. An identical-input comparison is a separate proposed application improvement; it is not implemented by this documentation update.

## What This Demos

Four healthcare AI scenarios, each showing:
- A **vulnerable system prompt** with no injection defenses
- A **defended system prompt** illustrating instructional mitigations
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

The following are intended prompt behaviors, not verified security controls. The application does not independently enforce sandboxing, immutable roles or escalation workflows.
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

Configure `ANTHROPIC_API_KEY` through Streamlit secrets outside version control. Never commit a real API key.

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
Enterprise Technology Leader & Educator  
Infrastructure · Cybersecurity · Responsible AI · Workforce Development

[Connect on LinkedIn](https://www.linkedin.com/in/jdmcclain/)  
[Explore my Technology Portfolio & Learning Lab](https://github.com/jdmc-services)

For professional opportunities, advisory inquiries, educational partnerships, or mentoring, please send me a direct message on LinkedIn.

---

*Educational demonstration only. Use fictional inputs; never submit real PHI, credentials, employer/client information, or production data.*

## Demonstration scope & data handling

This is an independent educational portfolio project. Use fictional scenarios and synthetic inputs only. Do not submit employer or client information, patient or student records, credentials, internal configurations, or nonpublic operational metrics. Do not include sensitive information in issues, pull requests, screenshots, or generated reports.

Examples and modeled results do not represent a real organization's assessment, deployment, or measured outcome. Framework references do not establish certification, endorsement, or verified compliance.

## External processing & test limitations

Running the scenarios sends the edited attack input and clean input, together with their respective system prompts, to Anthropic. Do not use real documents, patient identifiers, security incidents, or organizational details. Hosting logs, provider retention, telemetry, and deployment settings have not been verified here.

The current interface sends the attack input to the vulnerable prompt and the clean input to the defended prompt. Because both prompt and input differ, this is not a controlled measurement of defense effectiveness. Output may vary. Prompt instructions are illustrative safeguards, not proof of enforced sandboxing, immutable roles, human escalation, or protection against all attacks.

This demonstration must not be used for clinical triage, authorization decisions, or patient care.


## Learning evidence and related labs

Explain the difference between direct input and untrusted retrieved content. Identify the two changing variables in this demo and design a fair comparison with the same attack input, model and recorded settings. Label that comparison as proposed until actually run. Document one observed result, two controls that must be enforced outside the model, and one limitation. Do not claim a successful defense from a single response.

- [Local defensive AI security lab](https://github.com/jdmc-services/ai-security-labs) for isolated practice.
- [Technology Fluency](https://jdmc-services.github.io/technology-fluency-30-days/) for infrastructure, security and AI foundations.
- [Portfolio evidence guide](https://jdmc-services.github.io/technology-fluency-30-days/guides/portfolio.html) for presenting your own work accurately.

Built by JD McClain. Independent educational material. All examples remain synthetic; no application behavior, API configuration or deployment setting is changed by this documentation update.
