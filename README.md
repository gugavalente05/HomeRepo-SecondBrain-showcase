# HomeRepo-SecondBrain-showcase

A public showcase of my two private repos: a **home repo** (inspired by Matt Pocock's pattern) and a **second brain** (an Obsidian vault). I'm a Computer Science student at PUC-Rio, and this is how I'm building a system to organize what I learn and give AI agents like Claude Code the context they need to help me. Nothing private lives here, only the structure, the conventions and where I plan to take it.

## The second brain

The vault is a folder of Markdown notes linked with [[wiki links]], so over time it turns into a graph of what I know. New things land in an inbox, get rewritten into permanent notes in my own words, and get tied to a hub for the area they belong to (career, AI engineering, personal development and so on). There is a daily note, a weekly review, per-course notes, and a research area split in two: a raw folder with papers and sources that nobody edits, and a wiki folder with summaries that the agent maintains and has to back up by citing the source file.

It supports my learning in a few ways. I still take class notes by hand in a notebook because that's how things stick for me, so the vault is where I come back to rewrite the essentials and connect them to things I already know. The weekly review forces me to revisit what I studied instead of just moving on. And the research wiki lets me read papers on AI engineering with every claim traceable to its source. The agent summarizes and connects, but the thinking stays mine.

Next I want create a RAG based on what i am learning over this context graph, cover more of my courses, and use the graph to spot gaps, like topics with lots of loose notes and no hub. I also want to build study tracks for Python, TypeScript and current AI engineering, and eventually publish clean versions of some notes on Linkedin.

## The home repo

The idea is a mirror, in my own version, of Matt Pocock's home repo: one base repository that holds my workflow with agents, a link to each of my personal repositories, and a place to create my own skills as Markdown files.

The workflow part documents how I usually work: how I start a task, how I turn an idea into a spec and then into tickets, how I review what comes out. The skills lab is where I write, test and refine instructions for the agent, one Markdown file per skill. Even more, writing a skill to write inbox files (SecondBrain), where that is a pattern of implementation.

For learning, writing a skill is a good test: if I can't write down the steps, I don't understand the process yet. Each skill is also a versioned record of how my way of working evolves, and having context, repos and workflow ready means a session starts with the agent already knowing where I am. Next steps are writing down my full workflow in one reference file, creating my first skills (now i only have from others), adding hooks for small automations like opening the day with a summary of yesterday's note, and keeping a clear line between what is public, what is private and what the agent must never read.

## Privacy

Company repositories stay private, and secrets are off limits to the agent by explicit rule. This repo has no real notes in it.

## Stack

Obsidian, Markdown, Git/GitHub, Claude Code (skills and CLAUDE.md), Python, and TypeScript.

Gustavo Valente, [github.com/gugavalente05](https://github.com/gugavalente05)
