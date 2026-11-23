# Cloud models

PockPock uses models on your computer by default. **Cloud models** adds models from a cloud service, next to the local ones, in the model menus of Chat, PockPock Agent, OpenClaw and NemoClaw. You use your own account and pay the service directly.

Supported services: **NVIDIA NIM** (build.nvidia.com), **OpenAI** (platform.openai.com), **Claude** by Anthropic (platform.claude.com), and **Alibaba Cloud Model Studio**. OpenRouter was offered up to 0.2.8; 0.2.9 deletes a saved OpenRouter key and puts model choices that used it back to their defaults.

**OpenAI and Claude need an API key** from their developer platforms, billed per use. A ChatGPT or Claude.ai subscription is a separate account and does not include API use.

![The Cloud models page with NVIDIA NIM and Claude connected](images/cloud-models.png)

*The screenshots show sample models and sample key endings, not a real account.*

## Connect a service

1. Open **Workshop → Cloud models** and paste your API key (for Alibaba, choose the region the key belongs to). **Get a key** opens the service's key page.
2. Press **Connect**. PockPock checks the key with the service and saves it encrypted on this PC. A refused key is not saved.
3. Current models are switched on for you (for Claude: Opus 5.5, Sonnet 5.5 and Haiku 5.5; for OpenAI: GPT-5.1, GPT-5 and GPT-5 mini, or the newest GPT models your account offers). **Choose models** opens a searchable list of the service's chat models; tick the ones you want (up to 40 per service).
4. Open a chat's model menu. Cloud models are listed under **Cloud · sends data to the provider**.

![The model menu with local and cloud models](images/model-menu-cloud.png)

## What to know

- A cloud model receives the messages, files and tool results of the chats that use it. It is used **only when you pick it**; Smart route keeps choosing local models.
- If a cloud model fails (bad key, no credit, rate limit), the chat shows the error. PockPock does not switch to another model.
- **NemoClaw** has one model for its whole sandbox, so choosing a cloud model there applies to every NemoClaw chat. The menu says so.
- **PockPock Agent** still needs Ollama running for its local task classification, even when it plans and runs with a cloud model.
- **Disconnect** deletes the key and removes the service's models from every menu. Anything that was set to one of them goes back to its default: the chat model (Smart route), OpenClaw's model, the **Plan in steps** planner, and NemoClaw's sandbox model (back to its local model). The same happens when you untick a model in **Choose models**.
- PockPock adjusts each request to what the service accepts (for example, current Claude models refuse a custom temperature), so the same chat works with any of them.
- **NVIDIA NIM:** a valid key is checked against several NVIDIA models at once, so a model that does not answer no longer makes the key fail with "did not answer in time" (fixed in 0.2.9).

Details for developers: [Cloud models](https://github.com/PockPock9/PockPockAgent/blob/main/docs/features/cloud-models.md).
