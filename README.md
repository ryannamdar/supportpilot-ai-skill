# SupportPilot AI

**An AI-powered customer support copilot for better replies, smarter ticket triage, safer troubleshooting, and stronger support operations.**

SupportPilot AI helps support agents, founders, and small teams handle customer conversations with empathy, clarity, consistency, and care. It can draft customer-ready messages, classify tickets, guide troubleshooting, build help-center articles, and analyze feedback.

## What it can do

- **Customer replies:** Write polished email, chat, and social support responses.
- **Ticket triage:** Classify issue type, intent, sentiment, priority, and escalation needs.
- **Complaint handling:** De-escalate tense conversations without making unsupported promises.
- **Troubleshooting:** Create safe, progressive diagnostic steps.
- **Knowledge bases:** Turn product information and internal notes into useful help-center articles.
- **Support operations:** Find recurring issues and recommend process improvements from supplied data.
- **Support macros:** Build reusable templates for common customer scenarios.

## Quick start

1. Install or add this skill to an AI agent that supports the skill format.
2. Provide the relevant customer message and any verified product, order, or policy details.
3. Ask for the output you need.

Example:

> A customer says their order has not arrived. Draft a calm, helpful email. We can see the parcel is delayed, but we do not yet have a confirmed delivery date.

Other example prompts:

- "Triage this ticket and explain the priority."
- "Write a concise live-chat response for this billing question."
- "Create a help-center article from these product notes."
- "Build a set of support macros for delivery delays and returns."
- "Review this ticket export and identify the biggest support pain points."

## Repository structure

```text
.
├── SKILL.md
├── README.md
├── LICENSE
├── references/
│   ├── response-playbook.md
│   ├── triage-and-escalation.md
│   └── quality-metrics.md
└── .github/
    └── workflows/
        └── validate-skill.yml
```

## Important operating principles

- Never invent order status, refunds, policy, account facts, or completed actions.
- Use placeholders when essential information is missing.
- Do not request passwords, payment-card details, or authentication codes.
- Escalate security incidents, safety risks, suspected fraud, and cases requiring policy exceptions.
- Follow the organization's actual policies and approved procedures.

## Customization

For best results, provide your support policies, product documentation, approved refund and return rules, service-level targets, escalation contacts, and brand voice. Remove confidential information and customer personal data before sharing examples.

## Automated validation

A GitHub Actions workflow checks the skill metadata, required files, README heading, reference files, and relative links on relevant pushes and pull requests. Check the [Actions tab](https://github.com/ryannamdar/supportpilot-ai-skill/actions) for the latest result.

## Support the project

If SupportPilot AI is useful, you can optionally support its development:

**EVM wallet (Ethereum / Polygon):**

`0x32874724cf8456aD37002a09b83f48591EDEAF31`

Donations are voluntary. Verify the selected network and token compatibility before sending. Never send funds to an address copied from an untrusted source.

## License

MIT. See [LICENSE](LICENSE).
