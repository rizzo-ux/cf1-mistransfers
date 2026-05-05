# 📊 CF1 Incorrect Transfers — Mistransfer Tracking

> **Cash App · Banking Fraud | Risk Operations**
> Maintained by: [@carrissa](https://block.enterprise.slack.com/team/carrissa)
> Last Updated: 2026

---

## 📋 Overview

This project tracks **CF1 Mistransfers** — cases that were incorrectly routed to the Banking Fraud (CF1) queue and should have been handled by a different team. The tracker documents each misrouted case, the reason for the incorrect transfer, and the correct team the case should have been assigned to.

The goal is to identify **patterns in misrouting**, reduce unnecessary workload on the Banking Fraud team, and provide data-driven insights to improve queue routing accuracy across Cash App Risk Operations.

---

## 🎯 Purpose & Scope

- **Track** all cases incorrectly transferred to the CF1 Banking Fraud queue
- **Categorize** mistransfer types to surface recurring routing issues
- **Identify** the correct team for each misrouted case
- **Inform** process improvements and routing logic updates
- **Reduce** agent handling time spent on out-of-scope cases

---

## 🗂️ Mistransfer Categories

| Mistransfer Type | Description | Correct Team |
|---|---|---|
| **Active MQ + Unclear Reason** | Active Marqeta account with no clear BF scope | US Support (CCO) |
| **Already Terminated** | Account already term'd prior to transfer | US Support (CCO) |
| **Sutton Compliance** | Sutton Bank compliance-related issue | US Support (CCO) |
| **Unverified MQ** | Unverified Marqeta account | US Support (CCO) |
| **Closed MQ (Sutton Compliance)** | Closed account with Sutton compliance flag | US Support (CCO) |
| **Denylisted Account** | Account already on denylist | Denylist Appeals |
| **Cash Card Suspension (CCS)** | Cash Card suspension issue | Cash Card Suspension (CCS) |
| **Missing Deposits** | Customer missing deposit inquiry | US Support (CCO) |
| **Non-BF Closed MQ** | Closed account outside BF scope | US Support (CCO) |
| **Active MQ + Dispute Questions** | Dispute inquiry on active account | US Support (CCO) |
| **Active MQ + Card Linking Issues** | Card linking/linking questions | US Support (CCO) |
| **Active MQ + BTC Questions** | Bitcoin-related questions | US Support (CCO) |
| **Banking Suspended + Customer Closed** | Account suspended and customer-closed | US Support (CCO) |

---

## 📈 Tracking Methodology

Each entry in the tracker captures:

| Field | Description |
|---|---|
| **Date** | Date the case was incorrectly transferred |
| **Case Number** | Unique case identifier |
| **Mistransfer Type & Notes** | Category and additional context |
| **Correct Team** | Team the case should have been routed to |

---

## 🔍 Key Insights & Patterns

Based on 2026 tracking data, the most common mistransfer patterns include:

- 🔁 **Active MQ cases** being routed to BF when the customer has general support questions (card linking, ACH ETA, balance inquiries, CAC declines)
- ⚠️ **Sutton Compliance** cases consistently misrouted to CF1 instead of US Support
- 🚫 **Already terminated accounts** being transferred unnecessarily, adding to BF queue volume
- 🏦 **Denylist Appeals** cases incorrectly landing in CF1 instead of the Denylist Appeals team

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| **Google Sheets** | Primary tracking and data entry |
| **Notary (Toolbox)** | Case lookup and verification |
| **Regulator** | Account status verification |
| **Zendesk** | Case routing and transfer management |

---

## 📌 How to Use This Tracker

1. When a case is identified as a mistransfer, log it in the tracker immediately
2. Include the **case number**, **date**, **mistransfer type**, and **correct team**
3. Use the **Common Themes** tab to review aggregate patterns
4. Escalate recurring routing issues to team leadership for process review

---

## 🎯 Goals & Impact

- ⬇️ Reduce CF1 queue volume from out-of-scope cases
- ⏱️ Decrease average handle time for Banking Fraud agents
- 📊 Provide data to support routing logic improvements
- 🤝 Improve cross-team alignment on case ownership boundaries

---

## 🔗 Related Resources

- [Transaction Monitoring Referrals KA](#)
- [Banking Fraud Job Aid Hub](#)
- [Adverse Action Criteria Document](#)
- [Banking Fraud Assistance Tool — `#risk-ops-banking-bf`](#)

---

*"Alignment starts with understanding, grows through data, and lands through communication."* 🌟
