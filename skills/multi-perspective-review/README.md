# Multi-Perspective Review Agents

Four specialized agents that review product work from different professional perspectives.

## Setup

Copy these files into your project's `.claude/agents/` directory:

```bash
mkdir -p .claude/agents
cp executive.md designer.md engineer.md data-scientist.md .claude/agents/
```

Then customize each agent with your company's specific context — tech stack, business metrics, competitive landscape, etc.

## Usage

In Claude Code, you can invoke agents and ask them to review a document:

```
> @executive Review my PRD at Topics/feature-x/prd.md
> @designer Review the user flows in this proposal
> @engineer Give me a technical feasibility assessment of this PRD
> @data-scientist Review the metrics and experiment design in this spec
```

## Agents

| Agent | Role | Focuses On |
|-------|------|-----------|
| **Executive** | VP / C-Level | Business value, ROI, strategic fit, competitive advantage |
| **Designer** | Senior UX Lead | User needs, usability, accessibility, edge cases |
| **Engineer** | Engineering Lead | Feasibility, architecture, implementation effort, risks |
| **Data Scientist** | Analytics Lead | Metrics, experiment design, ML feasibility, causal inference |

## Customization Guide

Each agent has placeholder sections marked with `[Your Company]`. Replace these with:

- **Executive**: Your company's revenue, customer count, strategy, competitors
- **Designer**: Your design system, brand guidelines, target platforms
- **Engineer**: Your tech stack, infrastructure, domain systems
- **Data Scientist**: Your data sources, ML models, analytics tools

The example reviews use a generic "AI Agent for customer inquiries" feature — replace with an example relevant to your domain.
