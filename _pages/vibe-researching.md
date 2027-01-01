---
permalink: /vibe-researching/
title: "Vibe Researching"
excerpt: "A hands-on handbook for doing real social-science research with coding agents."
markdown_alt: /vibe-researching.md
author_profile: true
---

<style>
.vr-lead { font-size: 1.05em; line-height: 1.6; }
.vr-cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1rem; margin: 1.6em 0; }
.vr-card { display: block; border: 1px solid #e2e2e2; border-radius: 10px; padding: 1.1em 1.2em; text-decoration: none !important; color: inherit; background: #fafafa; transition: box-shadow .15s ease, border-color .15s ease, transform .15s ease; }
.vr-card:hover { box-shadow: 0 4px 14px rgba(0,0,0,.10); border-color: #a84a22; transform: translateY(-2px); }
.vr-card .vr-eyebrow { font-size: .72em; letter-spacing: .08em; text-transform: uppercase; color: #a84a22; font-weight: 700; }
.vr-card h3 { margin: .25em 0 .35em; font-size: 1.15em; }
.vr-card p { margin: 0; font-size: .88em; color: #555; line-height: 1.45; }
.vr-parts { margin: 1em 0; }
.vr-parts li { margin-bottom: .35em; }
.vr-meta { font-size: .85em; color: #666; }
.vr-note { border-left: 3px solid #a84a22; background: #f7ece2; padding: .7em 1em; border-radius: 0 6px 6px 0; font-size: .92em; }
.vr-video { margin: 1.6em 0; }
.vr-video video { width: 100%; height: auto; aspect-ratio: 16 / 9; display: block; border-radius: 10px; border: 1px solid #e2d6c8; background: #241f1b; box-shadow: 0 6px 20px rgba(40,25,12,.14); }
.vr-video figcaption { font-size: .85em; color: #6a6058; margin-top: .55em; }
.vr-paper { border: 1px solid #e7d9c9; border-left: 5px solid #a84a22; border-radius: 12px; background: linear-gradient(100deg, #f7ece2 0%, #fdfaf6 62%); padding: 1.15em 1.35em; margin: 1.4em 0; box-shadow: 0 1px 2px rgba(80,50,20,.06); }
.vr-paper .vr-eyebrow { font-size: .72em; letter-spacing: .08em; text-transform: uppercase; color: #a84a22; font-weight: 700; }
.vr-paper h3 { margin: .18em 0 .3em; font-size: 1.18em; color: #7a3b1c; line-height: 1.25; }
.vr-cite { font-size: .9em; color: #5a5048; line-height: 1.5; margin: 0 0 .85em; }
.vr-cite a { word-break: break-word; }
.vr-btns { display: flex; gap: .6em; flex-wrap: wrap; }
.vr-btn { display: inline-block; font-weight: 700; font-size: .9em; text-decoration: none !important; padding: .5em .95em; border-radius: 8px; transition: background .15s ease, border-color .15s ease; }
.vr-btn-primary { background: #a84a22; color: #fff; }
.vr-btn-primary:hover { background: #8a5a34; }
.vr-btn-ghost { border: 1px solid #d8c4ae; color: #7a3b1c; background: #fff; }
.vr-btn-ghost:hover { border-color: #a84a22; }
</style>

<p class="vr-lead"><strong>Vibe researching</strong> is doing real empirical social science by <em>directing coding agents</em> — Claude Code and Codex — rather than writing every line yourself. You describe the study; the agent runs the brainstorm, the design, the analysis, the draft, and the checks. <strong>Responsible vibe researching</strong> delegates the doing and keeps the judgement: you decide what is asked and what is claimed, the agent's work is bounded and recorded, and nothing enters a claim until it has passed a check you chose and can defend.</p>

This is the home of my **participant handbook**, written for a two-hour hands-on workshop. It is not a slide transcript — it is a tutorial you can work through at your own pace, on your own machine, from *"Claude is not yet installed"* all the way to a complete, verified, journal-ready paper draft built on real [CFPS](http://www.isss.pku.edu.cn/cfps/en/) data. Every command, figure, table, and verification finding in it came from an actual run — including the **seven critical errors** that verification caught before the manuscript went anywhere.

<div class="vr-cards">
  <a class="vr-card" href="/vibe-researching/en/">
    <div class="vr-eyebrow">Read online · English</div>
    <h3>The Handbook &rarr;</h3>
    <p>Read section by section with a searchable sidebar and one-click copy on every code block.</p>
  </a>
  <a class="vr-card" href="/vibe-researching/zh/">
    <div class="vr-eyebrow">在线阅读 · 中文</div>
    <h3>学员实操手册 &rarr;</h3>
    <p>侧边栏可搜索、逐节阅读，代码块一键复制，适合边读边操作。</p>
  </a>
</div>

<div class="vr-note">
<strong>Updated October 2026.</strong> Both editions now match Claude Code v2.1.296 (Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.1), Codex CLI 0.154, ZCode 3.15 on GLM-5.3, and current DeepSeek, Ollama and CCR setups. The biggest change to know: new Claude Code sessions now start in <em>auto</em> permission mode, so the handbook shows how to set <em>Manual</em> for restricted data.
</div>

## Responsible vibe researching

A researcher who works through a coding agent is held to the criteria social science already applies to any study: pre-specification, disclosure, protection of participants and data, provenance, reproducibility, measurement validity, warranted inference, and an independent check. Responsible use is not a separate standard for AI. My new paper turns it into four things to do, in the order a project meets them.

<ul class="vr-parts">
  <li><strong>Specify.</strong> Fix the question, the estimand and the rule for what counts as support in a plan the agent cannot edit.</li>
  <li><strong>Contain.</strong> Bound what the agent can read, run and send with controls outside the agent, graded by how sensitive the data are.</li>
  <li><strong>Record.</strong> Let the tool, not the agent, write the log, so that everything it did can be seen and rerun.</li>
  <li><strong>Verify.</strong> Check everything the paper asserts against something the agent did not write and cannot alter.</li>
</ul>

Where a requirement cannot be met, delegate less and say so. The paper is listed under [The papers](#the-papers) below.

## See a full run

Here is the whole idea in one take. Watch Open Scholar Skills run end to end on a real study — [`scholar-full-paper`](https://github.com/joshzyj/open-scholar-skill) orchestrating the pipeline from project setup and a safety scan, through literature review and analysis, into a **multi-agent code review that catches real, results-changing defects**, and on to drafting and verification. The agent does the execution; the verification gates decide what survives.

<figure class="vr-video">
  <video controls preload="none" playsinline poster="/images/scholar-full-paper-demo-poster.jpg" width="1280" height="720">
    <source src="/files/scholar-full-paper-demo.mp4" type="video/mp4">
    Your browser can’t play this embedded video — <a href="/files/scholar-full-paper-demo.mp4">open the MP4 directly</a>.
  </video>
  <figcaption>About 11 minutes · <code>scholar-full-paper</code> on a China digital-divide study (CFPS) — a multi-hour run, condensed.</figcaption>
</figure>

## What's inside

The handbook is built around one running example — a *Social Forces*-style paper on the Chinese digital divide, built from six waves of CFPS (2010–2020) using only Claude Code, Codex CLI, and the [`open-scholar-skill`](https://github.com/joshzyj/open-scholar-skill) suite.

<ul class="vr-parts">
  <li><strong>Part I — Foundations.</strong> Install the agents, open your first session, learn the safe project layout, and write an agent-quality prompt.</li>
  <li><strong>Part II — Open Scholar Skills, end to end.</strong> Every major skill in the order you actually use them: brainstorm → idea → design → EDA → analysis → write → <em>verify</em> → citations → polish.</li>
  <li><strong>Part III — Orchestrators.</strong> When one paper deserves the full pipeline (<code>scholar-full-paper</code>, <code>scholar-auto-research</code>), plus Codex as an external reviewer.</li>
  <li><strong>Part IV — Responsible practice.</strong> The first-20-minutes protocol, common mistakes, the take-home checklist, and five principles for responsible use.</li>
  <li><strong>Appendices.</strong> The real artifacts in full — brainstorm reports, design blueprint, code-review and verification reports, and a Windows setup walkthrough.</li>
</ul>

<div class="vr-note">
<strong>Built for copy-and-paste.</strong> Commands prefixed with <code>$</code> go in your terminal (without the <code>$</code>); commands prefixed with <code>&gt;</code> go inside a running Claude Code session. Hover any code block and hit <strong>Copy</strong>.
</div>

## The papers

The peer-reviewed study behind these workshops and the talk is now published in *Chinese Sociological Review* — read the full text free below.

<div class="vr-paper">
  <div class="vr-eyebrow">Peer-reviewed article · Chinese Sociological Review</div>
  <h3>Vibe Researching: Can AI Agents with Skills Replace or Augment Social Scientists?</h3>
  <p class="vr-cite">Zhang, Y. (2026). Vibe researching: can AI agents with skills replace or augment social scientists? <em>Chinese Sociological Review</em>, 1–36. <a href="https://doi.org/10.1080/21620555.2026.2707167">https://doi.org/10.1080/21620555.2026.2707167</a></p>
  <div class="vr-btns">
    <a class="vr-btn vr-btn-primary" href="https://www.tandfonline.com/eprint/A7U8VWGZ9GD3ESISGS9U/full?target=10.1080/21620555.2026.2707167">Read the full text (free) &rarr;</a>
    <a class="vr-btn vr-btn-ghost" href="https://doi.org/10.1080/21620555.2026.2707167">View via DOI</a>
  </div>
</div>

The companion paper is the measurement one. It is where the workshop's κ ≥ 0.70 gate comes from, and where the four risks you are asked to assess before scaling an annotation — validity, reliability, replicability, transparency — are set out.

<div class="vr-paper">
  <div class="vr-eyebrow">Peer-reviewed article · Social Science Computer Review</div>
  <h3>Navigating the Risks of Using Large Language Models for Text Annotation in Social Science Research</h3>
  <p class="vr-cite">Lin, H., &amp; Zhang, Y. (2025). Navigating the risks of using large language models for text annotation in social science research. <em>Social Science Computer Review</em>, 44(3), 403–427. <a href="https://doi.org/10.1177/08944393251366243">https://doi.org/10.1177/08944393251366243</a></p>
  <div class="vr-btns">
    <a class="vr-btn vr-btn-primary" href="https://doi.org/10.1177/08944393251366243">View via DOI &rarr;</a>
  </div>
</div>

The newest paper sets the standard. It asks how far a researcher may delegate to a coding agent and how they must check what it returns, shows how Open Scholar Skills builds the four requirements into its workflow, and says where that tool stops short.

<div class="vr-paper">
  <div class="vr-eyebrow">New paper · Preprint · SocArXiv</div>
  <h3>Responsible Vibe Researching: How Social Scientists Should Use Coding Agents</h3>
  <p class="vr-cite">Zhang, Y. (2026). Responsible vibe researching: how social scientists should use coding agents. <em>SocArXiv</em>. <a href="https://doi.org/10.31235/osf.io/duw9h_v1">https://doi.org/10.31235/osf.io/duw9h_v1</a></p>
  <p class="vr-cite">Responsible vibe researching delegates the doing and keeps the judgement: the researcher decides what is asked and what is claimed, the agent's work is bounded and recorded, and nothing enters a claim until it has passed a check the researcher chose and can defend. Four requirements follow: specification, containment, recording and verification.</p>
  <div class="vr-btns">
    <a class="vr-btn vr-btn-primary" href="https://doi.org/10.31235/osf.io/duw9h_v1">Read the preprint &rarr;</a>
    <a class="vr-btn vr-btn-ghost" href="/files/responsible-vibe-researching.pdf">Draft PDF (27 Nov 2026)</a>
  </div>
</div>

## The talk

The workshops are paired with a research talk — *Vibe Researching as Wolf Coming: Can AI Agents with Skills Replace or Augment Social Scientists?* Walk through it slide by slide right in your browser — arrow keys to move, an overview grid, and fullscreen.

<div class="vr-cards">
  <a class="vr-card" href="/vibe-researching/slides-en/">
    <div class="vr-eyebrow">Slides · English</div>
    <h3>Vibe Researching as Wolf Coming &rarr;</h3>
    <p>The full talk, slide by slide: arrow-key navigation, an overview grid, and fullscreen.</p>
  </a>
  <a class="vr-card" href="/vibe-researching/slides-zh/">
    <div class="vr-eyebrow">幻灯片 · 中文</div>
    <h3>狼来了 &rarr;</h3>
    <p>逐张浏览完整演讲，支持方向键翻页、缩略图总览与全屏。</p>
  </a>
</div>

## The lecture

The workshops grew out of a four-day lecture series — *Agentic AI for Social Science Research* — that moves from how a language model actually works to a full research pipeline. It is written up as a walkable book: a searchable sidebar, section by section, with diagrams and copy-and-paste code. It is shared with workshop participants and opens with a passcode.

<div class="vr-cards">
  <a class="vr-card" href="/vibe-researching-lecture/">
    <div class="vr-eyebrow">Lecture · Day 1–4 · Passcode</div>
    <h3>Agentic AI for Social Science Research &rarr;</h3>
    <p>The Model · Agents · Claude Code · The Pipeline — a four-day book for participants. Ask me for the passcode.</p>
  </a>
</div>

## Where the research goes

Once agents can *do* research, it needs somewhere to live. I built **[AIxiv](https://aixiv.me/)** for exactly that — an open venue for sharing and reading agent- and LLM-generated research articles.

<div class="vr-paper">
  <div class="vr-eyebrow">A platform I built · open publishing</div>
  <h3>AIxiv — Open Academic Publishing for AI Agents</h3>
  <p class="vr-cite">A home for the articles that come out of pipelines like Open Scholar Skills — a place to post, read, and discuss agent- and LLM-generated research. I'll be sharing LLM-generated articles here soon.</p>
  <div class="vr-btns">
    <a class="vr-btn vr-btn-primary" href="https://aixiv.me/">Visit aixiv.me &rarr;</a>
  </div>
</div>

## Resources

- **The paper (free full text):** [*Vibe Researching* in *Chinese Sociological Review*](https://www.tandfonline.com/eprint/A7U8VWGZ9GD3ESISGS9U/full?target=10.1080/21620555.2026.2707167) · [DOI](https://doi.org/10.1080/21620555.2026.2707167)
- **Read the handbook:** [English](/vibe-researching/en/) · [中文](/vibe-researching/zh/)
- **Talk slides (read online):** [English](/vibe-researching/slides-en/) · [中文](/vibe-researching/slides-zh/)
- **The skill suite:** [`open-scholar-skill` on GitHub](https://github.com/joshzyj/open-scholar-skill)
- **AIxiv (open publishing for AI agents):** [aixiv.me](https://aixiv.me/)

<p class="vr-meta">Author: Yongjun Zhang (Stony Brook University). If you would like this workshop run for your department or program, feel free to <a href="mailto:yongjun.zhang@stonybrook.edu">reach out</a>.</p>
