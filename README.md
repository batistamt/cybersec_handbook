# 📘 Thematic Notebook — Cybersecurity from Zero to Cyber Threat Intelligence (CTI)

##  Context and Objectives

The chosen topic for this thematic notebook was **Cybersecurity**, focusing on the learning path from the fundamentals of Information Security to concepts related to **Cyber Threat Intelligence (CTI)**, networks, attack techniques, and defense strategies.

The objective of this study was to create a practical "pocket guide" that could be used as a reference during cybersecurity studies, organizing essential concepts in a logical order for beginners.

### Study Objectives:

- Understand the fundamentals of cybersecurity and information security;
- Learn networking concepts applied to cybersecurity;
- Understand vulnerabilities, threats, and attack techniques;
- Study defensive strategies and security frameworks;
- Explore concepts related to penetration testing and threat intelligence;
- Create a structured study material using Artificial Intelligence as a learning assistant.

---

#  Source Curation

The sources used in this project were collected and uploaded into **NotebookLM**, where they were analyzed and used as a knowledge base for creating the cybersecurity guide.

The selected materials included introductory content, technical documentation, security guides, and cybersecurity references.

## Sources:

### 1. Cibersegurança — Guia Básico para Iniciantes (Level Group)

https://levelgroup.com.br/ciberseguranca-guia-basico-para-iniciantes/

Used to support:

- Cybersecurity fundamentals;
- Common threats;
- Basic protection concepts.

---

### 2. Como saber se meus dados vazaram e o que fazer — CNN Brasil

https://www.cnnbrasil.com.br/tecnologia/como-saber-se-meus-dados-vazaram-e-o-que-fazer/

Used to understand:

- Data leaks;
- Personal information exposure;
- Security incident impacts.

---

### 3. Atualizações de software e segurança — CIASC

https://www.ciasc.sc.gov.br/noticias/nao-ignore-a-importancia-das-atualizacoes-de-software-para-sua-seguranca/

Used to study:

- Software vulnerabilities;
- Security updates;
- Risk reduction through maintenance.

---

### 4. Penetration Testing Execution Standard (PTES)

http://www.pentest-standard.org/index.php?title=PTES_Technical_Guidelines

Used to understand:

- Pentesting methodology;
- Testing phases;
- Security assessment processes.

---

### 5. NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment

https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-115.pdf

Used as a technical reference for:

- Security testing;
- Vulnerability assessment;
- Security evaluation procedures.

---

### 6. CNCS — Safer Home Wi-Fi Practices

https://www.cncs.gov.pt/pt/boas-praticas/wi-fi-domestico-mais-seguro-em-4-passos/

Used for:

- Wireless security;
- Network protection;
- Secure Wi-Fi practices.

---

### 7. CERT.br — Internet Security Guide

https://cartilha.cert.br/livro/cartilha-seguranca-internet.pdf

Used for:

- Internet security fundamentals;
- User protection;
- Common cybersecurity practices.

---

### 8. CTI_Guia_de_Estudos.docx

Document focused on:

- Cyber Threat Intelligence;
- Threat analysis;
- Indicators of Compromise (IOC);
- Intelligence concepts.

---

### 9. Introduction to Cybersecurity — UNIARA

Used as an introductory reference for:

- Cybersecurity concepts;
- Security fundamentals;
- Beginner learning support.

---

#  Prompt Engineering and AI Workflow

## Step 1 — Knowledge Organization with NotebookLM

After uploading the selected sources into NotebookLM, the following prompt was used:

> "Você é um analista sênior de cibersegurança, sendo altamente técnico e didático. Pretendo criar um guia geral de redes para cibersegurança, cibersegurança, técnicas de invasão; como um 'guia de bolso' onde pretendo consultar durante meus estudos. Faça um relatório completo, com informações de todos os frameworks citados nas fontes e faça ligações com as outras fontes citadas também. Preciso de um guia completo, porém direto ao ponto, reunindo as informações mais importantes. Preciso que coloque o relatório em uma ordem que faça sentido para um estudante que está aprendendo cibersegurança do zero."

### Result:

NotebookLM generated a structured cybersecurity report containing:

- Fundamentals of information security;
- Networks concepts;
- Cyber attacks;
- Defense mechanisms;
- Security frameworks;
- Penetration testing concepts;
- Cyber Threat Intelligence.

The generated material was organized into a learning sequence suitable for someone starting from zero.

---

# Step 2 — Document Creation with Claude AI

After obtaining the structured report, Claude AI was used to transform the content into a formatted document.

Prompt used:

> "quero um arquivo como um guia de bolso com todo o essencial sobre em segurança da informação. adicione informações que achar necessário de FONTES CONFIÁVEIS. Quero um documento direto ao ponto, com o essencial e organizado em uma ordem que faça sentido para alguém que está começando a estudar cibersegurança do zero"

### Result:

Claude generated the final `.docx` document:

**Guia de Bolso — Cibersegurança do Zero ao Cyber Threat Intelligence**

The document was organized as a study reference covering:

- Security fundamentals;
- Networks;
- Attacks;
- Cryptography;
- Defense;
- Incident response;
- CTI;
- Tools;
- Career paths.

---

# 🛠️ Challenges and Troubleshooting

## 1. Organizing a broad subject

Challenge:

Cybersecurity contains many different areas, making it difficult to define a learning sequence.

Solution:

The prompt was designed to request a structured order from beginner concepts to advanced topics.

---

## 2. Avoiding superficial information

Challenge:

Generic cybersecurity explanations were not enough for a study guide.

Solution:

The prompt requested a technical and didactic approach, including frameworks and connections between different sources.

---

## 3. Transforming research into a practical document

Challenge:

The NotebookLM output was useful as research material but needed better formatting.

Solution:

Claude AI was used to convert the content into a structured pocket guide.

---

#  Final Study Guide Summary

## Information Security Fundamentals

Main principles:

### Confidentiality

Ensures information is accessed only by authorized users.

### Integrity

Ensures data is not modified improperly.

### Availability

Ensures systems and information remain accessible.

---

# Cybersecurity Areas Studied

## Networks

Topics:

- TCP/IP;
- Protocols;
- Network security;
- Wireless security.

---

## Attacks

Topics:

- Phishing;
- Malware;
- Social engineering;
- Web vulnerabilities;
- Network attacks.

---

## Defense

Topics:

- Security controls;
- Hardening;
- Monitoring;
- Incident response.

---

## Cyber Threat Intelligence (CTI)

Topics:

- Threat analysis;
- Indicators of Compromise;
- Threat actors;
- Intelligence frameworks.

---

#  Glossary

| Term | Definition |
|-|-|
| CTI | Cyber Threat Intelligence |
| IOC | Indicator of Compromise |
| CVE | Vulnerability identifier |
| SIEM | Security event monitoring platform |
| SOC | Security Operations Center |
| OSINT | Intelligence from public sources |
| TTP | Tactics, Techniques and Procedures |
| MFA | Multi-Factor Authentication |

---

#  Reusable Prompts

## Cybersecurity Study

"Explain this cybersecurity topic as a teacher, including concepts, examples, risks, and defense strategies."

---

## Vulnerability Analysis

"Analyze this vulnerability by explaining cause, impact, exploitation, and prevention."

---

## Learning Roadmap

"Create a cybersecurity learning roadmap from beginner to advanced level, including theory, tools, and practical exercises."

---

## Security Tool Research

"Explain this cybersecurity tool, its purpose, main features, and practical use cases."

---

# Conclusion

This project demonstrated how Artificial Intelligence tools can support the process of learning, organizing, and creating technical documentation.

The combination of NotebookLM for knowledge synthesis and Claude AI for document creation helped transform multiple cybersecurity sources into a structured study guide for continuous learning.
