# Reports and the Maintenance Manager

When a reply hangs, fails or gets something wrong, you can report it. PockPock keeps the exchange on your computer, and the **Maintenance Manager** can work through the reports and fix PockPock itself, with your approval at every step that matters.

## Report a reply

Under every assistant reply is a **Report** button (the flag next to **Copy reply**).

![The Report dialog under a reply](images/report-dialog.png)

1. Choose what went wrong: **It hung or never finished**, **It failed**, **The result was wrong**, or **Something else**.
2. Optionally describe what happened and what you expected.
3. **What will be saved** shows the exact exchange after personal details are hidden: your user folder, user name, email addresses and access tokens are replaced.
4. **Save report**. Reports stay on this PC; nothing is sent anywhere.

The **Maintenance** page lists your reports. Open one to correct its category or description, change its status, or delete it.

## The Maintenance Manager

The Manager takes a report, finds the cause in its own copy of the PockPock code, writes a fix **with a documentation update**, runs the checks, and shows you the change. It opens a **draft** pull request only after you press **Approve**. The project owner then reviews the pull request.

![Maintenance Manager setup: PockPock itself, Claude Code, OpenAI Codex or GitHub Copilot](images/maintenance-setup.png)

Set it up once, in three steps:

1. **Choose the AI.**
   - **PockPock itself** uses a model on your computer, so nothing leaves it. Local models are slower and fix fewer problems. The option **Use OpenClaw, so PockPock can run commands** lets it build and test while fixing; use it with a larger model.
   - **Claude Code** or **GitHub Copilot** use your own account. If one is not installed or not signed in, the button under it (**Install and connect…** or **Sign in to…**) installs it and opens its sign-in page.
2. **Connect GitHub.** PockPock signs in through the GitHub command-line tool; GitHub shows a one-time code to confirm in your browser.
3. **Allow a copy of PockPock.** Choose a folder and press **Allow and clone**. If your account cannot push to the project, PockPock uses your own fork.

Then press **Fix with…** on a report, or switch on **Keep fixing reports automatically** so it works through open reports one at a time. Each fix still waits for your approval.

## Good to know

- A fix is shown only when the checks pass and the documentation was updated. If the AI stopped early (for example a usage limit), the fix carries a warning.
- Claude Code, OpenAI Codex and GitHub Copilot send the report, the parts of the code they read and their changes to Anthropic, OpenAI or GitHub, and are used only after you connect them in PockPock. Setup says so before you choose them.
- Details for developers: [Problem reports and Maintenance](https://github.com/PockPock9/PockPockAgent/blob/main/docs/features/maintenance.md).
