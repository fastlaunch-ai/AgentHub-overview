# AgentHub

![AgentHub Command: a strategist kicks off the Northstar Coffee campaign, two client emails appear as cards, and a reply waits for approval](assets/command-chat-full.png)

**The AI operations OS for agencies and builders.** Describe the outcome a client needs. AgentHub designs the workflow, picks a model for each step, shows what it costs, and waits for your approval before anything goes out.

### You are the orchestrator

**LLM-agnostic. Bring your own key. Cloud or local.** AgentHub doesn't tie you to one AI company. Use **your own OpenRouter key** for hundreds of hosted models, connect OpenAI, Anthropic, Google Gemini, xAI, Mistral, DeepSeek or Groq directly, run open models on your own computer with **Ollama**, or mix both in one workflow. You decide which model does each step, what it may spend, and what gets approved. AgentHub does the coordinating.

> **Status: active private development.** AgentHub is proprietary software. This repository is a product overview only. The source code is not public, and there is no public release yet.

## At a glance

- **Outcome to workflow:** a plain-English goal becomes a workflow you can see and edit.
- **LLM-agnostic, 500+ models:** choose any model for every step, through your own OpenRouter key (BYOK) and local Ollama.
- **28 ready-made workflows:** start from a preset, with its modeled cost, runtime and risk shown up front.
- **See it before it goes out:** videos play in chat, and every social post is laid out like its app before you approve it.
- **Live screens:** watch several workflows side by side, and pop any screen out.
- **Scheduling built in:** run client work on a calendar, with reliability figures you can check.
- **Token economics:** see the cost of each step and the whole run, with a budget that pauses the run.
- **Human approval:** nothing is sent or published from your accounts until you say yes.
- **No platform task credits:** you use your own model keys.

## Watch it happen: from chat to posted

One message. One video. One Instagram Reel, and the rest of the week scheduled.

![AgentHub in chat: the prompt, the Higgsfield video, the Instagram post, and the week scheduled](assets/chat-to-posted.gif)

*Real AgentHub screens with sample services standing in for the AI model, Higgsfield, Instagram and Metricool. The video is a drawn sample, and nothing was sent to a real account. The video and "posted" screens were taken once the run had finished, so the Inspector beside them already shows every post.*

**1. Ask in chat.** One message covers the video, the Instagram Reel and the other platforms.

![The prompt in Command, asking for a launch video, an Instagram Reel and scheduled posts on five other platforms](assets/story-1-prompt.png)

**2. Get the video in chat.** Once you approve the request, Higgsfield makes the video, and it plays right where you asked for it.

![The finished launch video playing in the chat](assets/story-2-video.png)

**3. See the post before it goes out.** The approval shows the Reel laid out like Instagram, with the exact details listed under it.

![The approval request showing the Instagram Reel as a draft](assets/story-3-approve-post.png)

**4. Posted.** The post appears in chat and in the Inspector. It says **Posted** only once Instagram confirms it.

![The Instagram post marked Posted in the chat and in the Inspector](assets/story-4-posted.png)

**5. The rest of the week.** One approval schedules TikTok, YouTube, LinkedIn, Facebook and X through Metricool.

![Mock posts for TikTok, YouTube, LinkedIn, Facebook and X, each marked Scheduled](assets/story-5-week.png)

## One campaign, from brief to published posts

The rest of this page follows another job in more detail: **Northstar Coffee's Spring Cold Brew Drop**. The client wants five social posts by March 18. Here is how an agency runs it in AgentHub.

*Northstar Coffee, the people and the messages are fictional. Every screenshot shows the AgentHub interface with sample data.*

| Step | What happens | Model in this example |
| --- | --- | --- |
| 1. Client Brief | Read the brief and feedback in Gmail | Llama 3.2, running locally |
| 2. Hook & Angle Strategist | Choose the angle and write five hooks | Claude Opus 5.6 |
| 3. Platform Copywriter | Write for X, LinkedIn, Instagram and TikTok | DeepSeek V4.1 Flash |
| 4. Creative Assets | Create images, or video with Higgsfield | Gemini 3.8 Flash |
| 5. Human Approval Gate | Wait for you, then check posts and visuals against the brief | Claude Sonnet 5.6 |
| 6. Schedule & Publish | Publish approved posts and add them to the calendar | GPT-6 Luna |

## 1. Start in Command

The strategist types one line: *"Kick off Northstar Coffee's Spring Cold Brew Drop. The brief is in Gmail."*

AgentHub finds the client's emails and shows them as cards you can open, reply to or forward. It answers with a plan, and shows which model wrote it, how many tokens it used and what it cost. The reply to the client is drafted, but it waits for approval.

### Keep your hands on the keyboard

Type `/` in the middle of any chat to propose a workflow, create an image, check your email or switch models.

![The slash command menu open above the message composer, in the middle of the Northstar Coffee chat](assets/command-slash-menu.png)

### Or just say it

Press the microphone and speak your goal. AgentHub turns it into text for you to check before you send it.

## 2. See the plan on the Visual Workflow Graph

**Outcome-to-Workflow** turns the goal into six connected steps on a visual graph.

- **See the whole plan.** Every node shows its agent, its model, where that model runs, and its tools.
- **Change anything.** Add, move, reorder or duplicate steps, and undo when you change your mind.
- **Follow the handoffs.** Steps run in order, and each one passes its results on to the steps after it.
- **Put gates where they matter.** Mark any step to wait for your approval before it runs.

Save the workflow as a preset, and the next client campaign starts from there.

![The six-step Northstar Coffee pipeline: client brief, strategist, copywriter, creative assets, human approval gate, then schedule and publish](assets/workflow-graph.png)

## 3. Or start from the Preset Workflow Library & Blueprints

Agencies don't have to build from scratch. The library has **28 ready-made workflows**, plus packs and blueprints. You can also start from a business scenario, such as **Post Daily Content**, **Weekly Client Reporting** or **Monthly SEO Audit**.

Every card shows what to expect before you run it:

| Preset | Modeled runtime | Modeled cost | Risk | Automation | Review stages |
| --- | --- | --- | --- | --- | --- |
| **Social Media Pipeline** | 24 min | about $0.12 | Medium | 67% | 2 |
| **Content Factory** | 19 min | about $0.08 | Medium | 75% | 1 |
| **Research Pipeline** | 10 min | about $0.04 | Medium | 100% | None |
| **SEO Audit** | 11 min | about $0.06 | Medium | 67% | 1 |

**Install**, **Schedule** or **Run now** opens a proposal for you to review first. Runtime and cost are estimates, and the actual figures depend on the models you choose.

![The preset library with business scenarios, filters, and cards for Social Media Pipeline, Content Factory, Research Pipeline and SEO Audit](assets/preset-workflows.png)

## 4. Match each step to the right model with Model Intel

One model is rarely best at everything, so you orchestrate the mix. AgentHub gives you **500+ LLMs** through your own OpenRouter key and local Ollama, and lets you **mix and match them step by step**. For Northstar Coffee, a top-rated model sets the strategy, a fast, low-cost model writes the drafts, and a local model reads the brief.

**Model Intel** shows what you need to choose:

- **Ratings** for intelligence and coding, taken from published benchmarks. Models without a verified result say so.
- **Speed** in tokens per second, marked as measured or estimated.
- **Price** per million tokens, and context size.
- **Abilities** such as vision, tool calling and readiness for agent work.

![Model Intel comparing models by cost, speed, agent support, intelligence and coding, with the model picker open on OpenRouter and local Ollama options](assets/model-intel.png)

### Protection when a model changes or fails

- **Pin a version,** and get a warning when a model name can move to a newer version.
- **Answers are checked:** an empty or badly formatted answer is not passed on to the next step.
- **Set fallback models:** if the first model cannot answer, the next one takes over, and a **Fallback used** badge says so.

![Mission Control with five completed steps, one marked Fallback used, and the last step waiting for approval](assets/mission-control-fallback.png)

### Token economics

- **Before a run:** an estimated cost for the workflow.
- **During a run:** tokens and cost for every step, and a live total.
- **At the limit:** when a run reaches its budget, it pauses before the next step and asks whether to continue.
- **Always:** no platform task credits. You use your own model keys, and AgentHub does not meter your work in credits.

## 5. Run it in Mission Control, and approve what goes out

Mission Control follows the campaign live. Every step shows its status, model, time, tokens and cost, and opens to show its input and output. The budget bar tracks the whole run against its limit. A failed step can be retried without starting over.

When the last step is ready to post to LinkedIn, it stops. You see the exact text that will be published, then choose **Approve & Continue** or **Stop / Reject**. Posts for other channels go out the same way once their accounts are connected.

![Mission Control running the Northstar Coffee campaign at $0.08 of a $0.50 budget, with the LinkedIn post waiting for approval](assets/mission-control.png)

### Watch several workflows at once

The Inspector shows a live screen for each workflow that is running, one at a time or in a grid. **Pause**, **Approve** and **Stop** are on the screens.

![Three sample screens side by side in the Inspector, one of them waiting for approval](assets/live-screens.png)

Pop a screen out to keep it beside your work. It stays linked to its step in the workflow, which is highlighted.

![A pop-out monitor with a sample schedule waiting for approval, beside its highlighted workflow step](assets/live-screen-popout.png)

## 6. Schedule it on the Automation OS Calendar

One launch is a campaign. Every weekday at 09:00 is a service. Once the Northstar Coffee posts work, the agency schedules them next to research, client reports and the rest of its client work.

- **One calendar for everything:** see workflows and approvals by **Month, Week, Day or Agenda**, and drag a run to move it.
- **Conflict detection:** runs that start within 30 minutes of each other are flagged, and **Find next open slot** suggests a free time.
- **Stay in control:** filter to **High Risk**, or use **Pause all today** when a client asks you to hold everything.
- **Keep it tidy:** **Sweep approvals** closes requests that have passed their time limit, and **Run pass** checks for due work right away.

The strip at the top shows whether the automation can be trusted: missed runs, duplicates prevented, **Queue Depth**, **Retry Rate**, recovery rate, **Dead Letters** (runs that failed and need attention), schedule accuracy and an overall **Reliability Score**.

![Automation OS calendar for January 2027 with completed and scheduled client runs, below eight reliability readings](assets/automation-calendar.png)

## 7. Connect the agency stack

Connect the tools a campaign needs, each with your own account. Anything that changes data asks you first.

![Connected Systems with Gmail, GitHub, LinkedIn, Google Calendar and Higgsfield connected, and other tools ready to connect](assets/connected-tools.png)

Every tool shows where it really stands. In this sample workspace:

| Status | What it means | Examples |
| --- | --- | --- |
| **Connected** | This account is signed in and ready to use | Gmail, Google Calendar, GitHub, LinkedIn, Higgsfield |
| **Ready to connect** | Supported, and waiting for you to sign in | Instagram, TikTok, YouTube, Pinterest, Metricool |
| **Needs owner setup** | The workspace owner has to register an app with that service first | X / Twitter, Buffer |
| **Not available yet** | Listed, but it cannot be connected today | Hootsuite |

![Social and marketing tools with their real status, below the workspace's MCP servers](assets/connected-tools-social.png)

**Images** are built in, using your own OpenRouter key. **Videos** come from your own Higgsfield account and play in chat.

**MCP:** AgentHub is built around the Model Context Protocol, the open standard for connecting AI to tools. You can also list your own MCP servers in the workspace. Listing a server does not connect or authorize it by itself.

## 8. Your keys, your hardware, your workspace

**Bring your own key.** Connect OpenRouter with your own key for hosted models, or connect a provider such as OpenAI or Anthropic directly. Saved keys are encrypted and kept separate for each account. **Run models locally.** Connect Ollama to use open models on your own computer, free to use and with your messages to the model staying there.

![Model provider settings with OpenRouter and Ollama both connected](assets/settings.png)

**Make it comfortable.** Choose from dark and light themes, and switch between Compact and Comfortable density.

![Appearance settings with four themes and the Compact and Comfortable density toggle](assets/settings-appearance.png)

## Availability

AgentHub is being built in private and is not yet generally available. Features described here may change before release. Model counts, ratings, speeds and prices come from public sources and change over time.

## License

Copyright © 2027 AgentHub. All rights reserved. See [LICENSE](LICENSE).

Product names mentioned here are trademarks of their respective owners. Mentioning them does not imply affiliation or endorsement.
