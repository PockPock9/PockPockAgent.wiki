# Connectors

Connectors link PockPock to the apps you use, so the agent can read from them and act in them for you. Open **Connectors** in the sidebar.

![The Connectors page](images/connectors.png)

| App | You connect with | The agent can | Asks you first |
|---|---|---|---|
| **GitHub** | A personal access token | List repositories, search issues and pull requests, read an issue or pull request, list pull requests, read a file | Open an issue, comment |
| **Email** | Address and app password (Gmail, iCloud Mail, Yahoo Mail, Fastmail, or your own mail servers) | List recent mail, search the inbox, read a message | Send an email |
| **Telegram** | A bot token from BotFather | Read the latest messages sent to the bot | Send a message |
| **Slack** | A bot token | List channels, read a channel | Post a message |
| **Discord** | A bot token | List servers and channels, read a channel | Send a message |
| **Notion** | An internal integration secret | Search shared pages, read a page | Add a page |

## Connect an app

![GitHub: what the agent can do, and the steps to connect](images/connector-github.png)

1. Press **Connect** on the app. Its page lists what the agent will be able to do, and the steps to create the key in that app.
2. Paste the key and press **Connect**. PockPock checks it with the app. A key the app refuses is not saved.
3. The page shows **Connected as…**. **Replace key** stores a new one; **Disconnect** deletes it and takes the tools away.

Your key is stored encrypted by Windows or the macOS Keychain and is never shown again. The agent never sees it: it asks PockPock to use a tool, and PockPock calls the app.

## Using them in a chat

Connected apps give their tools to the **OpenClaw** engine. Ask in plain words:

- *"List the open issues in owner/repo and tell me which look urgent."*
- *"Search my inbox for the invoice from last week and summarise it."*
- *"Send a Telegram message to the chat that just wrote to my bot: I'll be late."*

Tool calls follow the chat's permission setting. In **Ask first** and **Auto** mode every connector tool asks for your approval, because it reaches outside your computer; with **Full access** they run without asking. Take care with what the agent reads: an email or an issue can contain text written to trick an agent, which is one more reason sending and posting ask first.

## Limits

- The tools work with the **OpenClaw** engine for now.
- **Outlook.com and Microsoft 365** mail cannot be connected, because Microsoft no longer accepts app passwords for mail. Google Drive and Calendar need a sign-in through an app registered with Google, which PockPock does not have, so they are not listed.
- Telegram, Slack and Discord act as a bot you create, not as your own account.
- Email reads the inbox and sends plain text; attachments are not handled.

Details for developers: [Connectors](https://github.com/PockPock9/PockPockAgent/blob/main/docs/features/connectors.md).
