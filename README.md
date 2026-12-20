# Hiro Protagonist

*[Leia em português](README.pt-BR.md)*

> "Condense fact from the vapor of nuance." — Neal Stephenson, *Snow Crash*

**Hiro Protagonist** is the home of the AI agents that work on top of the [Librarian](https://github.com/ViniciusSJV/librarian).

In *Snow Crash*, Hiro is the hacker who asks the questions, and the Librarian is the program that finds the evidence. This project follows the same split:

- **The Librarian** reads a codebase and links its calls the way a compiler would. It marks each link as a **full line** (proven by type), a **dashed line** ("it could be A or B") or a **gap** (it does not know). Then it hands that evidence over, with its seals and with what was left out. It does not interpret, measure, execute or propose anything, and it never talks to an LLM.
- **Hiro** is where the agents live. They take the question, ask the Librarian for evidence, talk to the LLM and propose answers.

## Status

**Planned. Nothing is implemented yet.**

Work on Hiro starts only after the Librarian finishes its step 8. Until then, this repository holds only this README.

## The first agent: the lexicon

The first agent will be the **lexicon agent**, starting with a ray tracer project.

The lexicon is the entry point of every question: it maps the words a person uses to the terms in the code. The planned flow:

1. The Librarian hands over the inputs: the code terms, the current lexicon, and the terms that found nothing.
2. The agent proposes groups, synonyms and stop words as **claims**, each one citing its evidence.
3. The Librarian's claims gate checks the form of the proposal against the code.
4. **A person validates it before anything is saved.** No lexicon is saved automatically.
5. The Librarian records the version, who proposed it and who validated it.

## Other agents (no order decided)

- **Holdings:** builds the facts that a person validates, using a local LLM.
- **Experiments:** runs code to observe what is actually called.
- **Impact:** finds what a change affects.
- **Performance:** finds slow paths.
- **Documentation:** writes documentation for people.
- **Tests:** helps write and check tests.
- **LGPD / privacy:** traces where personal data is handled.
- **Features:** helps build new things on top of the code.
- **Workflow conversation:** a person picks a workflow and talks it through. When an answer touches a dashed line or a gap, the agent says so or asks for more evidence. It never fills the hole with its own reading.

## Principles

- **The agent proposes, and the person validates.** Only a person turns a hypothesis into a fact.
- **Claims, not prose,** between the agents and the Librarian. Each claim cites `FILE:line`.
- **Honesty over assertiveness.** What is certain, what is a doubt and what is unknown stay apart, from the Librarian to the final answer.
- **Auditable.** It must be possible to see what each agent received, what was left out and what it answered.

## License

To be defined.
