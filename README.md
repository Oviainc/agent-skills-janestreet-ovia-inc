*Picture: this repository holds no image assets of its own, so the header carries none rather than an invented one.*

> Fork reference note: this repository is a fork of [janestreet/agent_skills](https://github.com/janestreet/agent_skills). Upstream code is unchanged from the fork point. OVIA additions are this header and the repository metadata only. Credit to Jane Street; the MIT licence is preserved in LICENSE.

# Agent Skills from Jane Street, on the OVIA shelf

## OVIA Inc Studio Lab

OVIA is a studio and a lab that designs, builds and runs technology for anyone, in any domain: technology that answers, learns, creates, immerses, protects and lasts, all of it managed end to end.

This fork holds Jane Street's collection of skills for AI agents and chatbots, each skill a directory holding a SKILL.md of instructions an agent can load. The opening entry is socratic-tutor, which turns a model into a strict personal tutor: diagnostic first, a skill map with levels, one question at a time, spaced review, and a final assessment.

The seat on the shelf is the skills format itself. OVIA work runs on loadable skill files across agent operations and context engineering, so a set published by a firm known for engineering rigour is a reference worth holding in its original form: how a skill states its levels, how it sequences questions, how it keeps a learner, or an agent, from skipping ahead. The tutoring pattern also speaks to the study discipline behind our learning programmes, and the collection is held for study and evaluation as the upstream set grows.

## Story

Jane Street is a trading firm whose engineering writing carries weight well beyond its own walls, and in 2026 the firm began publishing agent skills in the open, in the same SKILL.md format the wider agent ecosystem had settled on. The first skill, socratic-tutor, is a teaching instrument rather than a productivity trick: it diagnoses before it teaches, maps the topic into levels, asks one question at a time, and returns for spaced review before a final assessment.

The fork joined the collection from the weekly top-repositories digest in November 2026. We hold it as a study copy: patterns from the skill transfer directly into our own skills practice, and the upstream collection stays credited and unchanged below.

## Français

Ce dépôt est un fork de janestreet/agent_skills, dont le code reste inchangé depuis le point de fork; les ajouts OVIA se limitent à cet en-tête et aux métadonnées du dépôt. OVIA is a studio and a lab that designs, builds and runs technology for anyone, in any domain: technology that answers, learns, creates, immerses, protects and lasts, all of it managed end to end. La collection rassemble les compétences que Jane Street publie pour les agents IA et les robots conversationnels, chaque compétence formant un dossier avec un fichier SKILL.md d'instructions chargeables par un agent; la première entrée, socratic-tutor, transforme un modèle en tuteur personnel strict fondé sur la méthode socratique. Le fork siège sur l'étagère des compétences, comme référence de format et de rigueur pour notre propre pratique des compétences. Licence MIT conservée, crédit à Jane Street.

## Español

Este repositorio es un fork de janestreet/agent_skills, cuyo código permanece sin cambios desde el punto de fork; las adiciones de OVIA se limitan a este encabezado y a los metadatos del repositorio. OVIA is a studio and a lab that designs, builds and runs technology for anyone, in any domain: technology that answers, learns, creates, immerses, protects and lasts, all of it managed end to end. La colección reúne las habilidades que Jane Street publica para agentes de IA y chatbots, cada habilidad como una carpeta con un archivo SKILL.md de instrucciones que un agente puede cargar; la primera entrada, socratic-tutor, convierte un modelo en un tutor personal estricto basado en el método socrático. El fork ocupa la estantería de habilidades, como referencia de formato y de rigor para nuestra propia práctica de habilidades. Licencia MIT conservada, crédito a Jane Street.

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
