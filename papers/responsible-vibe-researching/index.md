---
layout: single
title: "Responsible vibe researching: how social scientists should use coding agents"
excerpt: "Yongjun Zhang (2026). SocArXiv preprint. Coding agents and the standards of social science: delegate the doing, keep the judgement."
permalink: /papers/responsible-vibe-researching/
author_profile: true
markdown_alt: /papers/responsible-vibe-researching.md
paper:
  title: "Responsible vibe researching: how social scientists should use coding agents"
  date: "2026-12-11"
  publisher: "SocArXiv"
  doi: "10.31235/osf.io/duw9h"
  pdf: /files/responsible-vibe-researching.pdf
  abstract: "Coding agents, AI systems that write and execute code, are entering social science faster than its standards adjust. Researchers direct them in natural language to carry out research tasks, a practice called vibe researching. In this Perspective, we ask how far a researcher may delegate to an agent and how they must check what it returns. Such work must meet the criteria that social science applies to any study, from pre-specification to measurement validity. Responsible vibe researching meets them by delegating the doing and keeping the judgement: the researcher decides what is asked and what is claimed, the agent's work is bounded and recorded, and nothing enters a claim until it has passed a check the researcher chose and can defend. Four requirements follow: specification, containment, recording and verification. We show how one research harness implements them, where it stops short, and what researchers can adopt without it."
---

{% include paper-body.md %}

**The four requirements**, in the order a project meets them:

1. **Specify.** Fix the question, the estimand, the rule for what counts as support and the decision points in a plan the agent cannot edit.
2. **Contain.** Bound what the agent can read, run and send with controls outside the agent, graded by how sensitive the data are (public, licensed, restricted, identifiable).
3. **Record.** Let the tool, not the agent, log every action, including abandoned paths, failed checks and overrides.
4. **Verify.** Check every output that enters a claim with an independent, blocking check matched to it; the check differs for recomputable numbers, agent-built measures and interpretive verdicts.

Where a requirement cannot be met, delegate less and disclose what was not met.

Related: [Vibe Researching (Chinese Sociological Review, 2026)](/papers/vibe-researching/) · [Vibe Researching handbook](/vibe-researching/) · [All publications](/publications/)
