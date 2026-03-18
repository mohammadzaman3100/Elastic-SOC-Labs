# Elastic-SOC-Labs
Hands-on Elastic SIEM labs focused on SOC analyst skills, detection engineering, alert triage, and incident investigation.

## Overview

This repository contains practical Elastic Security / SIEM projects built to develop real-world SOC analyst skills. Each lab simulates a security scenario and follows a workflow similar to what a junior SOC analyst would do in a real environment:

- ingest and review logs
- search and filter events in Kibana Discover
- build and tune detection rules
- investigate alerts
- document findings in cases
- summarize impact and recommended actions

The goal of this repository is to show practical experience with **Elasticsearch**, **Kibana**, **Logstash**, and **Elastic Security** through repeatable blue-team style projects.

---

## Skills Demonstrated

These labs are designed to strengthen and demonstrate skills in:

- SIEM fundamentals
- log ingestion and parsing
- KQL searching and filtering
- detection rule creation
- alert triage
- event correlation
- timeline-based investigation
- case management
- incident documentation
- blue team / SOC analyst workflows

---

## Tools and Technologies

- **Elasticsearch**
- **Kibana**
- **Logstash**
- **Elastic Security**
- **Docker Desktop**
- **KQL**
- **JSON log simulation**
- **macOS / Linux terminal workflows**

---

## Repository Structure

Each project is stored in its own folder and includes a dedicated `README.md` explaining:

- project objective
- lab setup
- data used
- detection logic
- investigation steps
- findings
- lessons learned

```text
elastic-soc-labs/
├── README.md
├── ssh-brute-force-detection/
│   └── README.md
├── web-login-bruteforce/
│   └── README.md
├── suspicious-powershell-activity/
│   └── README.md
├── impossible-travel-detection/
│   └── README.md
└── ransomware-behavior-lab/
    └── README.md
