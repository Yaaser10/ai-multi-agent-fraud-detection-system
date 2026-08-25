# AI Multi-Agent Fraud Detection & Investigation System

A multi-agent AI system that analyzes suspicious financial transactions using deterministic Python risk scoring, AI-powered investigation, automated routing, and human review.

## Key Features

- Transaction risk scoring
- Rule-based risk signals
- Low / Medium / High risk classification
- AI triage analysis
- AI investigation
- Decision recommendations
- Automated routing
- Human review for high-risk cases
- Final structured risk report

## System Architecture

```text
Transaction
     ↓
Python Risk Engine
     ↓
Risk Score + Signals
     ↓
Triage Agent
     ↓
Investigation Agent
     ↓
Decision Agent
     ↓
Routing Engine
     ↓
Human Review
     ↓
Final Risk Report
```

## How It Works

1. A customer profile and transaction are provided.
2. Python evaluates predefined risk signals.
3. The system calculates a deterministic risk score from 0–100.
4. The transaction is classified as Low, Medium, or High risk.
5. The Triage Agent explains the warning signals.
6. The Investigation Agent analyzes evidence and possible legitimate explanations.
7. The Decision Agent recommends an action.
8. Python routes the transaction based on risk.
9. High-risk cases require human review.
10. A final investigation report is generated.

## Risk Scoring

Example rules:

```text
Amount > 3x customer average    +30
Different country               +25
Late-night transaction          +20
High transaction velocity       +25
```

Risk levels:

```text
0–29    LOW
30–59   MEDIUM
60–100  HIGH
```

## Agents

### Triage Agent
Explains the transaction's risk level and warning signals.

### Investigation Agent
Analyzes:

- Evidence
- Possible legitimate explanations
- Concerns
- Missing information

### Decision Agent
Recommends:

```text
ALLOW
MANUAL REVIEW
ESCALATE
```

## Routing Engine

```text
LOW
→ Normal Processing

MEDIUM
→ Manual Review

HIGH
→ High-Risk Review Team
```

## Human-in-the-Loop

High-risk cases require human review.

```text
AI Analysis
    ↓
HIGH RISK
    ↓
Human Review
   /     \
ALLOW   REVIEW
```

## Important Principle

```text
Suspicious ≠ Proven Fraud
```

A high risk score indicates unusual behavior.

It does not prove that fraud occurred.

## AI + Python + Human Design

```text
Python
↓
Calculate
Score
Classify
Route

AI
↓
Explain
Investigate
Recommend

Human
↓
Review
Decide
Escalate
```

## Example

```text
Average Transaction: 800 EGP
Usual Country: Egypt

New Transaction:
Amount: 45,000 EGP
Country: Turkey
Time: 3 AM
Transactions Last Hour: 5
```

The system detects multiple risk signals and classifies the transaction accordingly.

## Final Report Structure

```text
1. Customer Profile
2. Transaction
3. Risk Score
4. Risk Signals
5. Triage Analysis
6. Investigation
7. Recommended Action
8. Routing
9. Human Review
```

## Tech Stack

- Python
- Groq API
- Qwen
- Google Colab
- Multi-Agent Architecture
- Rule-Based Risk Scoring
- Risk Analysis
- Automated Routing
- Human-in-the-Loop AI
- Secure API Key Management

## What I Learned

This project demonstrates:

- Deterministic risk scoring
- Multi-agent investigation
- Rule engines
- Risk-based routing
- AI explanation of structured signals
- Human oversight for high-risk decisions
- Separation between suspicious behavior and confirmed fraud

## Project Purpose

This project explores how deterministic Python rules, AI agents, and human review can work together to investigate suspicious financial transactions safely and transparently.
