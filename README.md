# AgentHub

**Describe the outcome you want. AgentHub designs the workflow, shows you what it should cost, and runs it with you in control.**

AgentHub is a workflow intelligence system for individuals and businesses who want to hand digital work to AI agents without losing sight of what those agents do or spend. Chat is how you talk to it. Workflows are what you get.

![AgentHub Command: a chat showing two emails as cards, an answer with its model, tokens and cost, and a Gmail reply waiting for approval](assets/command-chat-full.png)

*Screenshots show AgentHub with sample data.*

> **Status: active private development.** AgentHub is proprietary software. This repository is a product overview only. The source code is not public, and there is no public release yet.

## How it works

1. **Describe a goal** in plain English.
2. **Review the workflow** AgentHub proposes: the steps, the agents, the models and the estimated cost.
3. **Run it** and watch each step live, approving sensitive actions as they come up.
4. **Save it** as a preset to reuse or schedule.

## What makes it different

### Outcome to workflow

Start with the result, not a blank canvas. AgentHub turns a goal into a step-by-step workflow you can edit on a visual graph. Each step can have its own agent and model, and passes its results on to the steps that follow.

### Keyboard-first Command

Type `/` to propose a workflow, create an image, check your email or switch models without leaving the keyboard. The model in use is always shown in the composer.

![The slash command menu open above the message composer](assets/command-slash-menu.png)

### Model and local AI freedom

Use the models you want, with your own keys. Bring your own OpenRouter key to reach a wide range of hosted models, or run open models on your own hardware with Ollama. You can mix both in one workflow and compare models by cost, speed and capability.

![Model provider settings with OpenRouter and Ollama both connected](assets/settings.png)

### Cost-aware control

- **See the cost before you run**, with an estimate for the workflow.
- **Watch it as you go**, with tokens and cost updating as each step works.
- **Set a budget.** When a run reaches its limit, it pauses before the next step and asks whether to continue.
- **No platform task credits.** You use your own model keys, and AgentHub does not meter your work in credits.

### Human approval gates

Sensitive actions, such as changing data in a connected app, stop and wait for a person. You see what is about to happen, then approve or reject it.

### Live execution and preview: Mission Control

Follow a run as it happens. Every step shows its status, model, time, tokens and cost, and opens to show its input and output. Approvals are answered right on the step that is waiting, and a failed step can be retried without starting over.

![Mission Control: a four-step run at $0.10 of a $0.50 budget, with one step waiting for approval to send an email](assets/mission-control.png)

### Connected tools and MCP

Bring the apps you already use into your workflows, including Gmail, Google Calendar and GitHub. Generate images alongside your other work. AgentHub is also built around the Model Context Protocol (MCP), the open standard for connecting AI to tools.

### A workspace that fits you

Choose from dark and light themes, and switch between Compact and Comfortable density.

![Appearance settings with four themes and the Compact and Comfortable density toggle](assets/settings-appearance.png)

## Availability

AgentHub is being built in private and is not yet generally available. Features described here may change before release.

## License

Copyright © 2027 AgentHub. All rights reserved. See [LICENSE](LICENSE).

Product names mentioned here are trademarks of their respective owners. Mentioning them does not imply affiliation or endorsement.
