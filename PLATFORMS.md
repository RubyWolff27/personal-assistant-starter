# PLATFORMS.md: notes for the assistant

For the assistant running setup. Only list what has been checked against the company's own pages (checked 15 to 17 Dec 2026). Apps change often, so **never guess a menu name**. If a setting isn't listed here, ask the person what they see on screen. Items marked **Check with user** are not verified.

All four are always-on assistants with their own cloud computer, memory and scheduled tasks. If you are a different assistant, use the defaults in [AGENTS.md](AGENTS.md).

## Shared cautions for the first week

- Keep the first routine to reading and reporting only.
- Don't switch on any "always allow" or auto-approve setting.
- Treat every spend or send prompt as a hard stop until the person says yes.

## Grok Bot

- **Memory and files:** remembers preferences and files between chats. Bots on one account share a cloud computer. Vault option: built-in memory first, or one "About me" file.
- **Routines:** Bot name > Details > Routines (phone: Bot profile > Routines). A new routine waits for its next scheduled time, so use **Test** to show it now.
- **Approvals:** approval cards. Saying yes in chat approves one open card. Purchase auto-approve can be turned on by asking in chat, so keep it **off** in week one.
- **Logins:** Settings > General > Vault holds logins and cards the Bot shouldn't see as plain text. Mention it only if they ask about passwords.
- Note for Grok Bot users: this memory vault is separate from Grok Bot's Settings > General > Vault, which is for logins and cards.
- **Gaps:** usage limits reset weekly.

## Meta Muse

- **Access:** free to use, with optional paid plans. 18+. App, muse.ai, or WhatsApp.
- **Memory:** file-based memory ("Memory.md"). Muse also learns in the background from chats and connected apps, so suggest a quick "What do you remember about me?" check in week one. The person can ask Muse to remember or forget things.
- **Approvals:** Muse asks before actions like sending an email or making a purchase. Settings > Permissions: suggest Connectors and Web access set to **Always ask** for the first week.
- **Files:** Library tab. **Routines:** ask in chat; list under the assistant icon > Upcoming.
- **Mac app:** can read Messages and WhatsApp if allowed. Leave off in week one.
- **Check with user:** whether saved reusable skills are supported (not documented).

## ChatGPT Dots

- **Access:** ChatGPT Plus and Pro, 18+, and eligible Business, Enterprise, Edu and Healthcare workspaces. Set up at chatgpt.com/dots on desktop or in the app. Not on mobile web.
- **Memory:** a dot receives ChatGPT memories and keeps its own saved memories. Deleting the dot starts deletion of its own memories.
- **Apps:** dot profile > Customize > Plugins. Disconnecting an app doesn't delete what the dot already learned.
- **Rules:** Custom Instructions tell the dot when to ask. Have it save the Step 2 rules there: "Draft replies, but always wait for my approval before sending."
- **Routines:** ask in chat. Review or pause under Scheduled, or in Activity via the more options (...) menu.
- **Cautions:** a dot can send email without asking again if its instructions already authorised that message and its recipients. A dot's own email address can start conversations. Keep both off in week one. ChatGPT Wallet (US Plus and Pro) asks for approval of every purchase.
- **Pause:** more options (...) in the dot's profile > Pause.

## Claude Duet

- **Access:** Pro, Max, Ultra and Team plans, in 153 countries. Not available on plans billed in the UK, EEA or Switzerland. iPhone, Android, Mac, or web at claude.ai/duet.
- **Memory:** uses the same Claude account, so memory, skills and connectors from Claude carry over. Memory settings: Settings > Memory (or Settings > Your Claude).
- **Connectors:** apps already connected to Claude carry over. The person starts every connection.
- **Approvals:** designed to ask before important actions such as sending or paying, but Anthropic says it won't always ask first, for example when running a scheduled task. So week-one routines stay read-and-report.
- **Built in:** a morning brief each day, and checks of connected apps every few hours. If the brief is already on, tailor it instead of adding a second one.
- **Routines:** ask in chat to set reminders or repeating tasks.

## Sources

- Grok Bot: docs.x.ai/grok-bot; grok.com/product/bot/changelog (1.11.1 and 1.11.2)
- Muse: about.fb.com, "Meet Muse: Your Personal AI Agent, Now in the EU" (7 Dec 2026); Meta Help Center, "How to customize Muse's personality and memories"
- Dots: help.openai.com, "Getting started with your dot"; openai.com, "Bringing dots to more people in ChatGPT"
- Claude Duet: support.claude.com, "Get started with Claude Duet"; claude.com/changelog, "Claude Duet out of research preview"
