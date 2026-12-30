# SME Business Management AI

An AI-powered business management assistant concept designed to help small and medium-sized enterprises (SMEs) organize operational priorities, evaluate improvement opportunities, and make more structured decisions.

## Project overview

Small and medium-sized businesses often need to balance limited time, people, and financial resources while handling day-to-day operations. This project explores how a carefully designed AI assistant can help managers turn a list of business needs and improvement initiatives into a realistic, prioritized action plan.

The initial use case is a **Business Planning Agent**. It adapts sprint-planning practices to a broader business-management context: instead of prioritizing only software backlog items, the agent can organize business initiatives such as improving cash flow, reducing operating costs, strengthening customer service, reviewing sales processes, training employees, and improving internal workflows.

## Objectives

- Organize business demands and improvement initiatives.
- Classify initiatives by type, urgency, and expected impact.
- Prioritize work using explicit business criteria.
- Respect the company's available capacity and resource constraints.
- Identify dependencies and missing information.
- Explain why each initiative is recommended, deferred, or sent for refinement.
- Support management decisions without replacing professional judgment.

## Initial agent: Business Planning Agent

The agent receives a short description of the company, its current situation, planning period, available capacity, and a list of initiatives.

It then:
1. Classifies each initiative.
2. Evaluates urgency and business impact.
3. Orders initiatives according to the priorities defined by the manager.
4. Builds a feasible action plan within the available capacity.
5. Explains each decision.
6. Separates initiatives that do not fit from those that need more information.

## Example business areas

- Financial management and cash flow
- Sales and customer relationship management
- Marketing and market positioning
- People management and training
- Operations and process improvement
- Customer service and experience
- Strategic planning and performance indicators

## Repository structure

```text
sme-business-management-ai/
├── README.md
├── prompts/
│   └── business-planning-agent.md
├── examples/
│   └── sample-business-backlog.md
└── docs/
    ├── project-scope.md
    └── responsible-use.md
```

## Current status

**Prompt design and documentation — initial version.**

This repository documents the agent concept and its prompt. It does not currently include a deployed chatbot, backend, integrations, or a production-ready AI application.

## How to use the prompt

1. Open `prompts/business-planning-agent.md`.
2. Replace the bracketed fields with information about the company.
3. Add the business initiatives to the backlog section.
4. Submit the completed prompt to an AI assistant.
5. Review the proposed plan and validate assumptions before making business decisions.

## Limitations

The quality of the recommendations depends on the accuracy and completeness of the information provided. The agent must not invent financial data, estimates, resources, or business facts. Its output is decision support, not a substitute for accounting, legal, HR, or other qualified professional advice.

## Future improvements

- Add specialized agents for finance, sales, people management, and operations.
- Create standardized intake forms for business initiatives.
- Add sample datasets and evaluation scenarios.
- Develop a conversational interface.
- Evaluate recommendation quality, consistency, and usefulness with realistic SME scenarios.

## Author

Project developed as a portfolio study in prompt engineering and the application of AI to business management.
