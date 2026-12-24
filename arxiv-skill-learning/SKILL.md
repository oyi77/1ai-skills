---
name: arxiv-skill-learning
description: Orchestrate continuous learning of new skills from arXiv papers: patrol, extract, test, and solidify new skills.
---

name
 description

 arxiv-skill-learning

 Orchestrates the continuous learning of new skills from arXiv papers. Use this to trigger a learning cycle, which fetches papers, extracts code/skills, and solidifies them.

const learner = require('./index');
const result = await learner.main();

- Patrol: Checks arXiv for relevant new papers (Agent, LLM, Tool Use).

- Extract: Uses arxiv-skill-extractor to generate skill code.

- Test: Runs generated tests.

- Solidify: Commits the new skill to the workspace.

- Target Categories: cs.AI, cs.CL, cs.LG, cs.SE

- Schedule: Hourly