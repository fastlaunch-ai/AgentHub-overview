# AgentHub

**Describe the outcome you want. AgentHub designs the workflow, shows you what it should cost, and runs it with you in control.**

AgentHub is a workflow intelligence system for individuals and businesses who want to hand digital work to AI agents without losing sight of what those agents do or spend. Chat is how you talk to it. Workflows are what you get.

![AgentHub Command: a chat showing two emails as cards, an answer with its model, tokens and cost, and a Gmail reply waiting for approval](assets/command-chat-full.png)

*Screenshots show AgentHub with sample data.*

> **Status: active private development.** AgentHub is proprietary software. This repository is a product overview only. The source code is not public, and there is no public release yet.

## At a glance

- **Outcome to workflow:** a plain-English goal becomes a workflow you can see and edit.
- **500+ LLMs:** choose a model for every step, through your own OpenRouter key and local Ollama.
- **Token economics:** see the cost of each step and the whole run, with a budget that pauses the run.
- **Human approval:** sensitive actions wait for your yes.
- **No platform task credits:** you use your own model keys.

## How it works

1. **Describe a goal** in plain English.
2. **Review the workflow** AgentHub proposes: the steps, the agents, the models and the estimated cost.
3. **Run it** and watch each step live, approving sensitive actions as they come up.
4. **Save it** as a preset to reuse or schedule.

## Visual Workflow Graph

Start with the result, not a blank canvas. **Outcome-to-Workflow** turns your goal into connected steps on a visual graph, ready to edit.

- **See the whole plan.** Every node shows its agent, its model, where that model runs, and its tools.
- **Change anything.** Add, move, reorder or duplicate steps, and undo when you change your mind.
- **Follow the handoffs.** Steps run in order, and each one passes its results on to the steps after it.
- **Put gates where they matter.** Mark any step to wait for your approval before it runs.

![A five-step product launch workflow on the visual graph, with a different model on each node and an approval gate on the last step](assets/workflow-graph.png)

## Model Intel & Multi-LLM Orchestration

One model is rarely best at everything. AgentHub gives you **500+ LLMs** through your own OpenRouter key and local Ollama, and lets you **mix and match them step by step**. In a single workflow, a fast model can gather research, a private local model can sort it, a strong reasoning model can write, and a coding model can build.

**Model Intel** helps you pick the right one for each step:

- **Ratings** for intelligence and coding, taken from published benchmarks. Models without a verified result say so.
- **Speed** in tokens per second, marked as measured or estimated.
- **Price** per million tokens, and context size.
- **Abilities** such as vision, tool calling and readiness for agent work.

![Model Intel comparing models by cost, speed, agent support, intelligence and coding, with the model picker open on OpenRouter and local Ollama options](assets/model-intel.png)

### Your keys, your hardware

Connect OpenRouter with your own key for hosted models. Connect Ollama to run open models on your own computer, free to use and with your messages staying there.

![Model provider settings with OpenRouter and Ollama both connected](assets/settings.png)

## Token Economics

Know what work costs before, during and after it runs.

- **Before:** an estimated cost for the workflow.
- **During:** tokens and cost for every step, and a live total for the run.
- **At the limit:** when a run reaches its budget, it pauses before the next step and asks whether to continue.
- **Always:** no platform task credits. You use your own model keys, and AgentHub does not meter your work in credits.

## Mission Control

Follow a run as it happens. Every step shows its status, model, time, tokens and cost, and opens to show its input and output. The budget bar tracks the whole run against its limit. A failed step can be retried without starting over.

![Mission Control: a four-step run at $0.09 of a $0.50 budget, with one step waiting for approval to send an email](assets/mission-control.png)

### Human approval gates

Sensitive actions, such as changing data in a connected app, stop and wait for a person. You see exactly what is about to happen, then approve or reject it on the step that is waiting.

## Keyboard-first Command

Type `/` to propose a workflow, create an image, check your email or switch models without leaving the keyboard. The model in use is always shown in the composer.

![The slash command menu open above the message composer](assets/command-slash-menu.png)

## Connected tools and MCP

Bring the apps you already use into your workflows, including Gmail, Google Calendar and GitHub. Generate images alongside your other work. AgentHub is also built around the Model Context Protocol (MCP), the open standard for connecting AI to tools.

## A workspace that fits you

Choose from dark and light themes, and switch between Compact and Comfortable density.

![Appearance settings with four themes and the Compact and Comfortable density toggle](assets/settings-appearance.png)

## Availability

AgentHub is being built in private and is not yet generally available. Features described here may change before release. Model counts, ratings, speeds and prices come from public sources and change over time.

## License

Copyright © 2027 AgentHub. All rights reserved. See [LICENSE](LICENSE).

Product names mentioned here are trademarks of their respective owners. Mentioning them does not imply affiliation or endorsement.
