> **Ovia Inc fork** — We maintain this fork of [janestreet/agent_skills](https://github.com/janestreet/agent_skills), Jane Street's collection of skills for AI agents and chatbots, each skill a directory holding a SKILL.md of instructions an agent can load. The opening entry is socratic-tutor, which turns a model into a strict personal tutor: diagnostic first, a skill map with levels, one question at a time, spaced review, and a final assessment.
>
> **Story:** when a firm known for engineering rigour publishes its agent skills in the open, the set is worth shelf space on that fact alone — and the format matches the one our own skills practice uses, so patterns transfer directly. A tutoring skill built on the Socratic method also speaks to the study discipline our learning programmes run on. The fork sits on the skills shelf for study and evaluation as the upstream collection grows. Upstream credit: Jane Street. License: MIT (see LICENSE). The upstream project is documented below.

---

# Agent skills from Jane Street

A collection of skills for AI agents and chatbots.
Each skill is a directory containing a `SKILL.md` file
with instructions for the agent.

## Skills

- **socratic-tutor** — turns an LLM into a strict personal tutor that teaches a
  topic of your choice using the Socratic method: a diagnostic, a skill map with
  levels 0-5, one question at a time, spaced review, and a final assessment.

## How to use

With a coding agent that supports the common `SKILL.md` format, copy the skill
directory into your agent's skills folder, then ask the agent to use it
("teach me X").

With a plain chatbot, paste the body of the skill's `SKILL.md` into the chat
(or into a custom/system prompt), followed by what you want it to do.
