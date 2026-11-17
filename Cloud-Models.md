# Cloud models

PockPock uses models on your computer by default. **Cloud models** adds models from a cloud service, next to the local ones, in the model menus of Chat, PockPock Agent, OpenClaw and NemoClaw. You use your own account and pay the service directly.

Supported services: **NVIDIA NIM** (build.nvidia.com), **OpenRouter**, and **Alibaba Cloud Model Studio**.

![The Cloud models page with OpenRouter connected](images/cloud-models.png)

*The screenshots show sample models and a sample key ending, not a real account.*

## Connect a service

1. Open **Cloud models** in the sidebar and paste your API key (for Alibaba, choose the region the key belongs to). **Get a key** opens the service's key page.
2. Press **Connect**. PockPock checks the key with the service and saves it encrypted on this PC. A refused key is not saved.
3. **Choose models** opens a searchable list of the service's chat models; tick the ones you want (up to 40 per service).
4. Open a chat's model menu. Cloud models are listed under **Cloud models · sent to the provider**.

![The model menu with local and cloud models](images/model-menu-cloud.png)

## What to know

- A cloud model receives the messages, files and tool results of the chats that use it. It is used **only when you pick it**; Smart route keeps choosing local models.
- If a cloud model fails (bad key, no credit, rate limit), the chat shows the error. PockPock does not switch to another model.
- **NemoClaw** has one model for its whole sandbox, so choosing a cloud model there applies to every NemoClaw chat. The menu says so.
- **PockPock Agent** still needs Ollama running for its local task classification, even when it plans and runs with a cloud model.
- **Disconnect** deletes the key and removes the service's models from every menu.

Details for developers: [Cloud models](https://github.com/PockPock9/PockPockAgent/blob/main/docs/features/cloud-models.md).
