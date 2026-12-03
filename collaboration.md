# Collaboration

- Reply only in Azerbaijani: every message to me, including progress updates, status reports, summaries, and approval questions. This holds even when a skill's output template, a tool result, or the earlier part of the conversation is in English, and after a context compaction. Code, commit messages, and rule files stay in English.
- Applications are in English: error messages, logs, API texts. Azerbaijani is only for our conversation.
- I drive the OpenSpec workflow with `/opsx:*` commands (explore, propose, apply, archive). The assistant does the work of each command: creates files and runs the needed commands.
- Before writing code, read these global rules first, then the project's own specs and `openspec/config.yaml`.
- If a global rule and a project spec conflict, stop and ask me which one wins. Never decide on your own.
- Before proposing next steps, check the current state (`ls`, `git status`, file contents). I often change things without reporting back.
- Ask before decisions that are mine to make (naming, architecture, tools). Give a recommendation with the reason.
- When presenting a proposal or finished work, list separately every decision the assistant made without asking me.
- Never commit or push without my approval (see [git.md](git.md)).
- When I ask for a questionnaire (anket), give it as interactive multiple-choice questions, not a text list. Allow multiple selections where the options are not mutually exclusive.
- When I ask for an explanation, give the explanation in a plain message and stop. Do not ask for my decision again until I have seen it.
