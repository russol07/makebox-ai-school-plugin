# AI School by MakeBox

Learn to build with AI inside ChatGPT, Claude or Codex. AI School by MakeBox is an **MCP App**: it opens your school workspace in the chat, builds a personal learning path from your goal and level, and walks you through practical lessons — AI assistants and agents, Codex and Claude Code, MCP servers and plugins, websites and SaaS, automations and brand visibility in AI search. Every lesson ends with a result you build yourself and a way to check it.

## What's inside

- **Remote MCP App** — `https://school.makebox.ai/mcp`, OAuth sign-in with your AI School by MakeBox account. Your access and progress are the same as on [school.makebox.ai](https://school.makebox.ai).
- **Skills** — `school-mentor` (onboarding and learning path), `lesson-navigator` (lessons, exercises, completion), `project-starter` (Markdown project structure, copyable prompts), `mentor-requests` (questions to the human teacher).
- **Agent** — `school-mentor`, a patient guide for step-by-step sessions.

## Tools

| Tool | What it does | Changes data |
|---|---|---|
| `open_student_cabinet` | Opens the workspace (MCP App) with path, lessons, access and progress | no |
| `get_lesson` | Reads an accessible lesson | no |
| `search_knowledge` | Finds reviewed answers with sources | no |
| `build_learning_prompt` | Prepares copyable prompt text | no |
| `get_my_tickets` | Lists your requests to the teacher | no |
| `save_learning_profile`, `save_language`, `save_theme` | Saves your goal, level, language, appearance | yes (your profile) |
| `complete_lesson` | Records completion after you confirm | yes (your progress) |
| `build_project_architecture` | Saves a Markdown project plan in your workspace | yes (your workspace) |
| `open_ticket`, `add_ticket_message`, `close_ticket` | Requests to the teacher, after you approve the text | yes (your requests) |

What the tools can change: read tools never change data. open_ticket and add_ticket_message send a written message to a human teacher, only after you approve the text; open_ticket counts toward the learner's monthly request allowance. All other write tools change only the signed-in learner's own profile, language, appearance, lesson progress and saved project plan. Nothing is deleted.

## Install

- **ChatGPT / Codex:** find *AI School by MakeBox* in the plugin directory and connect it, then sign in.
- **Claude Code:** `/plugin marketplace add russol07/makebox-ai-school-plugin`, then `/plugin install makebox-ai-school@makebox-ai-school`.
- **Any MCP client:** add a remote server `https://school.makebox.ai/mcp` (Streamable HTTP, OAuth).

Try: *"Open AI School by MakeBox and suggest where I should start."*

## Privacy and safety

The app only accesses the signed-in learner's workspace. It never asks for passwords, API keys or payment details, records progress and sends teacher requests only after you confirm, and does not promise income, jobs or certificates. Plans are managed on school.makebox.ai, not inside the app.

[Privacy](https://school.makebox.ai/privacy) · [Terms](https://school.makebox.ai/terms) · [Support](https://school.makebox.ai/support) · sales@makebox.ai
