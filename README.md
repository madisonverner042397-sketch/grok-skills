# grok-skills

**414 `SKILL.md` playbooks for [Grok Bot](https://docs.x.ai/grok-bot/overview).** Browse them on the website, or install the whole catalog from this repo.

<p>
  <a href="https://grokbotskills.vercel.app"><strong>Website → grokbotskills.vercel.app</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/jaskirat1616/grok-skills">GitHub</a>
  &nbsp;·&nbsp;
  <a href="https://docs.x.ai/grok-bot/overview">Grok Bot docs</a>
</p>

[![Website](https://img.shields.io/badge/website-grokbotskills.vercel.app-111111)](https://grokbotskills.vercel.app)
[![Skills](https://img.shields.io/badge/skills-414-111111)](https://grokbotskills.vercel.app)
[![License](https://img.shields.io/badge/license-MIT-111111)](LICENSE)

We write the skills. Grok Bot is xAI's product. This catalog is not affiliated with xAI.

## What a skill is

A skill is a folder with a `SKILL.md` file. Grok Bot reads that file and follows it like a playbook: how to review a PR, write an ADR, harden a Dockerfile, plan a launch, draft a cold email.

Each skill lives here:

```
skills/<name>/SKILL.md
```

Open any skill on the site, or jump straight to the file in this repo.

## Install

Add the catalog as a marketplace source:

```bash
grok plugin marketplace add jaskirat1616/grok-skills
```

Or clone and copy one skill into Grok's skills folder:

```bash
git clone https://github.com/jaskirat1616/grok-skills.git
cp -R grok-skills/skills/<skill-name> ~/.grok/skills/
```

Grok Bot looks for `~/.grok/skills/<name>/SKILL.md`.

## Browse

The searchable catalog is here:

**https://grokbotskills.vercel.app**

Download a ZIP of any skill from the site, or grab just the `SKILL.md`. Source for every skill is this repository.

## Layout

```
grok-skills/
├── README.md
├── LICENSE
└── skills/
    ├── code-reviewer/SKILL.md
    ├── dockerfile-pro/SKILL.md
    ├── pr-description-writer/SKILL.md
    └── …414 skills
```

This repo is skills only. No website source. The site is a separate catalog that points here.

## What's inside

Playbooks for shipping software, reviewing code, writing docs, DevOps, research, and a handful of everyday tools. Highlights:

- **Code & review** — code-reviewer, test-driven-development, debug-detective, secure-code-review
- **Shipping** — pr-description-writer, github-actions-builder, dockerfile-pro, release-notes-writer
- **Design & writing** — frontend-design, technical-writer, blog-post-writer, prompt-engineer
- **Planning** — project-planner, adr-author, spec-driven-development

The full list is below. Prefer the [website](https://grokbotskills.vercel.app) if you want search.

## Add a skill

1. Copy `skills/0-template` (or any nearby skill) to `skills/<kebab-name>`.
2. Fill in YAML frontmatter: `name`, `description`, `license`.
3. Write the playbook in `SKILL.md`. Keep it concrete. Tell the agent when to use it and what to do.
4. Add the skill to the catalog table below.
5. Run `python3 scripts/check_frontmatter.py` (needs PyYAML). CI runs the same check on every pull request.
6. Open a pull request.

A skill should be one job, not a dump of notes.

## License

MIT. Individual skills keep the license in their frontmatter (usually MIT or Apache-2.0). Harvested from open-source agent-skill repos and community contributions. Original authors stay in each file.

Not affiliated with xAI.

## Catalog

414 skills. Name links to the website. Folder links to the file in this repo.

| Skill | Folder |
| --- | --- |
| [0 Template](https://grokbotskills.vercel.app/skills/0-template) | [`0-template`](skills/0-template/SKILL.md) |
| [Ab Test Analyzer](https://grokbotskills.vercel.app/skills/ab-test-analyzer) | [`ab-test-analyzer`](skills/ab-test-analyzer/SKILL.md) |
| [Academy Guide](https://grokbotskills.vercel.app/skills/academy-guide) | [`academy-guide`](skills/academy-guide/SKILL.md) |
| [Accessible Color Review](https://grokbotskills.vercel.app/skills/accessible-color-review) | [`accessible-color-review`](skills/accessible-color-review/SKILL.md) |
| [Add To My Skills](https://grokbotskills.vercel.app/skills/add-to-my-skills) | [`add-to-my-skills`](skills/add-to-my-skills/SKILL.md) |
| [Adr Author](https://grokbotskills.vercel.app/skills/adr-author) | [`adr-author`](skills/adr-author/SKILL.md) |
| [Affine Notion Brainstorming](https://grokbotskills.vercel.app/skills/affine-notion-brainstorming) | [`affine-notion-brainstorming`](skills/affine-notion-brainstorming/SKILL.md) |
| [Affine Notion Database Design](https://grokbotskills.vercel.app/skills/affine-notion-database-design) | [`affine-notion-database-design`](skills/affine-notion-database-design/SKILL.md) |
| [Affine Notion Document Writing](https://grokbotskills.vercel.app/skills/affine-notion-document-writing) | [`affine-notion-document-writing`](skills/affine-notion-document-writing/SKILL.md) |
| [Affine Notion Feedback Review](https://grokbotskills.vercel.app/skills/affine-notion-feedback-review) | [`affine-notion-feedback-review`](skills/affine-notion-feedback-review/SKILL.md) |
| [Affine Notion Information Retrieval](https://grokbotskills.vercel.app/skills/affine-notion-information-retrieval) | [`affine-notion-information-retrieval`](skills/affine-notion-information-retrieval/SKILL.md) |
| [Affine Notion Kanban](https://grokbotskills.vercel.app/skills/affine-notion-kanban) | [`affine-notion-kanban`](skills/affine-notion-kanban/SKILL.md) |
| [Affine Notion Knowledge Base](https://grokbotskills.vercel.app/skills/affine-notion-knowledge-base) | [`affine-notion-knowledge-base`](skills/affine-notion-knowledge-base/SKILL.md) |
| [Affine Notion Mind Mapping](https://grokbotskills.vercel.app/skills/affine-notion-mind-mapping) | [`affine-notion-mind-mapping`](skills/affine-notion-mind-mapping/SKILL.md) |
| [Affine Notion Note Taking](https://grokbotskills.vercel.app/skills/affine-notion-note-taking) | [`affine-notion-note-taking`](skills/affine-notion-note-taking/SKILL.md) |
| [Affine Notion Project Planning](https://grokbotskills.vercel.app/skills/affine-notion-project-planning) | [`affine-notion-project-planning`](skills/affine-notion-project-planning/SKILL.md) |
| [Affine Notion Task Management](https://grokbotskills.vercel.app/skills/affine-notion-task-management) | [`affine-notion-task-management`](skills/affine-notion-task-management/SKILL.md) |
| [Affine Notion Team Collaboration](https://grokbotskills.vercel.app/skills/affine-notion-team-collaboration) | [`affine-notion-team-collaboration`](skills/affine-notion-team-collaboration/SKILL.md) |
| [Affine Notion Time Management](https://grokbotskills.vercel.app/skills/affine-notion-time-management) | [`affine-notion-time-management`](skills/affine-notion-time-management/SKILL.md) |
| [Affine Notion Tracking Tables](https://grokbotskills.vercel.app/skills/affine-notion-tracking-tables) | [`affine-notion-tracking-tables`](skills/affine-notion-tracking-tables/SKILL.md) |
| [Affine Notion Visual Organization](https://grokbotskills.vercel.app/skills/affine-notion-visual-organization) | [`affine-notion-visual-organization`](skills/affine-notion-visual-organization/SKILL.md) |
| [Affine Notion Workflow Design](https://grokbotskills.vercel.app/skills/affine-notion-workflow-design) | [`affine-notion-workflow-design`](skills/affine-notion-workflow-design/SKILL.md) |
| [Affine Notion Workspace Organization](https://grokbotskills.vercel.app/skills/affine-notion-workspace-organization) | [`affine-notion-workspace-organization`](skills/affine-notion-workspace-organization/SKILL.md) |
| [Agent Character Charter](https://grokbotskills.vercel.app/skills/agent-character-charter) | [`agent-character-charter`](skills/agent-character-charter/SKILL.md) |
| [Agent Handoff Brief](https://grokbotskills.vercel.app/skills/agent-handoff-brief) | [`agent-handoff-brief`](skills/agent-handoff-brief/SKILL.md) |
| [Agent Skills Best Practices](https://grokbotskills.vercel.app/skills/agent-skills-best-practices) | [`agent-skills-best-practices`](skills/agent-skills-best-practices/SKILL.md) |
| [Agent Skills Spec](https://grokbotskills.vercel.app/skills/agent-skills-spec) | [`agent-skills-spec`](skills/agent-skills-spec/SKILL.md) |
| [Ai Ml Engineering](https://grokbotskills.vercel.app/skills/ai-ml-engineering) | [`ai-ml-engineering`](skills/ai-ml-engineering/SKILL.md) |
| [Ai Tools Setup](https://grokbotskills.vercel.app/skills/ai-tools-setup) | [`ai-tools-setup`](skills/ai-tools-setup/SKILL.md) |
| [Algorithmic Art](https://grokbotskills.vercel.app/skills/algorithmic-art) | [`algorithmic-art`](skills/algorithmic-art/SKILL.md) |
| [Analytics Agent](https://grokbotskills.vercel.app/skills/analytics-agent) | [`analytics-agent`](skills/analytics-agent/SKILL.md) |
| [Api And Interface Design](https://grokbotskills.vercel.app/skills/api-and-interface-design) | [`api-and-interface-design`](skills/api-and-interface-design/SKILL.md) |
| [Api Designer](https://grokbotskills.vercel.app/skills/api-designer) | [`api-designer`](skills/api-designer/SKILL.md) |
| [Api Docs Writer](https://grokbotskills.vercel.app/skills/api-docs-writer) | [`api-docs-writer`](skills/api-docs-writer/SKILL.md) |
| [Apple Store Submit](https://grokbotskills.vercel.app/skills/apple-store-submit) | [`apple-store-submit`](skills/apple-store-submit/SKILL.md) |
| [Automation Agent](https://grokbotskills.vercel.app/skills/automation-agent) | [`automation-agent`](skills/automation-agent/SKILL.md) |
| [Awkward Message Helper](https://grokbotskills.vercel.app/skills/awkward-message-helper) | [`awkward-message-helper`](skills/awkward-message-helper/SKILL.md) |
| [Aws Cost Optimizer](https://grokbotskills.vercel.app/skills/aws-cost-optimizer) | [`aws-cost-optimizer`](skills/aws-cost-optimizer/SKILL.md) |
| [Bank Fee Refund](https://grokbotskills.vercel.app/skills/bank-fee-refund) | [`bank-fee-refund`](skills/bank-fee-refund/SKILL.md) |
| [Bash Script Hardening](https://grokbotskills.vercel.app/skills/bash-script-hardening) | [`bash-script-hardening`](skills/bash-script-hardening/SKILL.md) |
| [Benefits And Support Check](https://grokbotskills.vercel.app/skills/benefits-and-support-check) | [`benefits-and-support-check`](skills/benefits-and-support-check/SKILL.md) |
| [Blind Bias Blind Spot](https://grokbotskills.vercel.app/skills/blind-bias-blind-spot) | [`blind-bias-blind-spot`](skills/blind-bias-blind-spot/SKILL.md) |
| [Blind Calibration](https://grokbotskills.vercel.app/skills/blind-calibration) | [`blind-calibration`](skills/blind-calibration/SKILL.md) |
| [Blind Chestertons Fence](https://grokbotskills.vercel.app/skills/blind-chestertons-fence) | [`blind-chestertons-fence`](skills/blind-chestertons-fence/SKILL.md) |
| [Blind Consider The Opposite](https://grokbotskills.vercel.app/skills/blind-consider-the-opposite) | [`blind-consider-the-opposite`](skills/blind-consider-the-opposite/SKILL.md) |
| [Blind Curse Of Knowledge](https://grokbotskills.vercel.app/skills/blind-curse-of-knowledge) | [`blind-curse-of-knowledge`](skills/blind-curse-of-knowledge/SKILL.md) |
| [Blind Dunning Kruger](https://grokbotskills.vercel.app/skills/blind-dunning-kruger) | [`blind-dunning-kruger`](skills/blind-dunning-kruger/SKILL.md) |
| [Blind Falsification](https://grokbotskills.vercel.app/skills/blind-falsification) | [`blind-falsification`](skills/blind-falsification/SKILL.md) |
| [Blind Johari Window](https://grokbotskills.vercel.app/skills/blind-johari-window) | [`blind-johari-window`](skills/blind-johari-window/SKILL.md) |
| [Blind Ladder Of Inference](https://grokbotskills.vercel.app/skills/blind-ladder-of-inference) | [`blind-ladder-of-inference`](skills/blind-ladder-of-inference/SKILL.md) |
| [Blind Red Team](https://grokbotskills.vercel.app/skills/blind-red-team) | [`blind-red-team`](skills/blind-red-team/SKILL.md) |
| [Blind Survivorship Bias](https://grokbotskills.vercel.app/skills/blind-survivorship-bias) | [`blind-survivorship-bias`](skills/blind-survivorship-bias/SKILL.md) |
| [Blind Unknown Unknowns](https://grokbotskills.vercel.app/skills/blind-unknown-unknowns) | [`blind-unknown-unknowns`](skills/blind-unknown-unknowns/SKILL.md) |
| [Blog Post Writer](https://grokbotskills.vercel.app/skills/blog-post-writer) | [`blog-post-writer`](skills/blog-post-writer/SKILL.md) |
| [Blog Writer](https://grokbotskills.vercel.app/skills/blog-writer) | [`blog-writer`](skills/blog-writer/SKILL.md) |
| [Book Summarizer](https://grokbotskills.vercel.app/skills/book-summarizer) | [`book-summarizer`](skills/book-summarizer/SKILL.md) |
| [Boundary Setting Scripts](https://grokbotskills.vercel.app/skills/boundary-setting-scripts) | [`boundary-setting-scripts`](skills/boundary-setting-scripts/SKILL.md) |
| [Brainstorming](https://grokbotskills.vercel.app/skills/brainstorming) | [`brainstorming`](skills/brainstorming/SKILL.md) |
| [Branch Cleanup](https://grokbotskills.vercel.app/skills/branch-cleanup) | [`branch-cleanup`](skills/branch-cleanup/SKILL.md) |
| [Brand Copy](https://grokbotskills.vercel.app/skills/brand-copy) | [`brand-copy`](skills/brand-copy/SKILL.md) |
| [Brand Copy Landing](https://grokbotskills.vercel.app/skills/brand-copy-landing) | [`brand-copy-landing`](skills/brand-copy-landing/SKILL.md) |
| [Brand Design](https://grokbotskills.vercel.app/skills/brand-design) | [`brand-design`](skills/brand-design/SKILL.md) |
| [Brand Guidelines](https://grokbotskills.vercel.app/skills/brand-guidelines) | [`brand-guidelines`](skills/brand-guidelines/SKILL.md) |
| [Browser Testing With Devtools](https://grokbotskills.vercel.app/skills/browser-testing-with-devtools) | [`browser-testing-with-devtools`](skills/browser-testing-with-devtools/SKILL.md) |
| [Calibrated Forecaster](https://grokbotskills.vercel.app/skills/calibrated-forecaster) | [`calibrated-forecaster`](skills/calibrated-forecaster/SKILL.md) |
| [Canvas Design](https://grokbotskills.vercel.app/skills/canvas-design) | [`canvas-design`](skills/canvas-design/SKILL.md) |
| [Changelog Generator](https://grokbotskills.vercel.app/skills/changelog-generator) | [`changelog-generator`](skills/changelog-generator/SKILL.md) |
| [Changelog Keeper](https://grokbotskills.vercel.app/skills/changelog-keeper) | [`changelog-keeper`](skills/changelog-keeper/SKILL.md) |
| [Chart Chooser](https://grokbotskills.vercel.app/skills/chart-chooser) | [`chart-chooser`](skills/chart-chooser/SKILL.md) |
| [China A Share Fundamentals](https://grokbotskills.vercel.app/skills/china-a-share-fundamentals) | [`china-a-share-fundamentals`](skills/china-a-share-fundamentals/SKILL.md) |
| [China A Share News](https://grokbotskills.vercel.app/skills/china-a-share-news) | [`china-a-share-news`](skills/china-a-share-news/SKILL.md) |
| [China A Share Quote](https://grokbotskills.vercel.app/skills/china-a-share-quote) | [`china-a-share-quote`](skills/china-a-share-quote/SKILL.md) |
| [China Market Overview](https://grokbotskills.vercel.app/skills/china-market-overview) | [`china-market-overview`](skills/china-market-overview/SKILL.md) |
| [Ci Cd And Automation](https://grokbotskills.vercel.app/skills/ci-cd-and-automation) | [`ci-cd-and-automation`](skills/ci-cd-and-automation/SKILL.md) |
| [Ci Fix Loop](https://grokbotskills.vercel.app/skills/ci-fix-loop) | [`ci-fix-loop`](skills/ci-fix-loop/SKILL.md) |
| [Cited Research Report](https://grokbotskills.vercel.app/skills/cited-research-report) | [`cited-research-report`](skills/cited-research-report/SKILL.md) |
| [Clang Format Lint](https://grokbotskills.vercel.app/skills/clang-format-lint) | [`clang-format-lint`](skills/clang-format-lint/SKILL.md) |
| [Claude Api](https://grokbotskills.vercel.app/skills/claude-api) | [`claude-api`](skills/claude-api/SKILL.md) |
| [Close Stale Prs](https://grokbotskills.vercel.app/skills/close-stale-prs) | [`close-stale-prs`](skills/close-stale-prs/SKILL.md) |
| [Cloud Model Deployment](https://grokbotskills.vercel.app/skills/cloud-model-deployment) | [`cloud-model-deployment`](skills/cloud-model-deployment/SKILL.md) |
| [Cloudflare Block Countries](https://grokbotskills.vercel.app/skills/cloudflare-block-countries) | [`cloudflare-block-countries`](skills/cloudflare-block-countries/SKILL.md) |
| [Cmtraceopen Agent Soul](https://grokbotskills.vercel.app/skills/cmtraceopen-agent-soul) | [`cmtraceopen-agent-soul`](skills/cmtraceopen-agent-soul/SKILL.md) |
| [Code Explainer](https://grokbotskills.vercel.app/skills/code-explainer) | [`code-explainer`](skills/code-explainer/SKILL.md) |
| [Code Review](https://grokbotskills.vercel.app/skills/code-review) | [`code-review`](skills/code-review/SKILL.md) |
| [Code Review And Quality](https://grokbotskills.vercel.app/skills/code-review-and-quality) | [`code-review-and-quality`](skills/code-review-and-quality/SKILL.md) |
| [Code Review Team Agent](https://grokbotskills.vercel.app/skills/code-review-team-agent) | [`code-review-team-agent`](skills/code-review-team-agent/SKILL.md) |
| [Code Reviewer](https://grokbotskills.vercel.app/skills/code-reviewer) | [`code-reviewer`](skills/code-reviewer/SKILL.md) |
| [Code Simplification](https://grokbotskills.vercel.app/skills/code-simplification) | [`code-simplification`](skills/code-simplification/SKILL.md) |
| [Codeql Java](https://grokbotskills.vercel.app/skills/codeql-java) | [`codeql-java`](skills/codeql-java/SKILL.md) |
| [Coderabbitloop](https://grokbotskills.vercel.app/skills/coderabbitloop) | [`coderabbitloop`](skills/coderabbitloop/SKILL.md) |
| [Codexloop](https://grokbotskills.vercel.app/skills/codexloop) | [`codexloop`](skills/codexloop/SKILL.md) |
| [Comms Notion](https://grokbotskills.vercel.app/skills/comms-notion) | [`comms-notion`](skills/comms-notion/SKILL.md) |
| [Comms Slack](https://grokbotskills.vercel.app/skills/comms-slack) | [`comms-slack`](skills/comms-slack/SKILL.md) |
| [Comms Whatsapp](https://grokbotskills.vercel.app/skills/comms-whatsapp) | [`comms-whatsapp`](skills/comms-whatsapp/SKILL.md) |
| [Competitive Analysis](https://grokbotskills.vercel.app/skills/competitive-analysis) | [`competitive-analysis`](skills/competitive-analysis/SKILL.md) |
| [Complaint Letter](https://grokbotskills.vercel.app/skills/complaint-letter) | [`complaint-letter`](skills/complaint-letter/SKILL.md) |
| [Computer And Browser Use](https://grokbotskills.vercel.app/skills/computer-and-browser-use) | [`computer-and-browser-use`](skills/computer-and-browser-use/SKILL.md) |
| [Concept Explainer](https://grokbotskills.vercel.app/skills/concept-explainer) | [`concept-explainer`](skills/concept-explainer/SKILL.md) |
| [Condition Based Waiting](https://grokbotskills.vercel.app/skills/condition-based-waiting) | [`condition-based-waiting`](skills/condition-based-waiting/SKILL.md) |
| [Consciousness Science Lens](https://grokbotskills.vercel.app/skills/consciousness-science-lens) | [`consciousness-science-lens`](skills/consciousness-science-lens/SKILL.md) |
| [Constraint Driven Development](https://grokbotskills.vercel.app/skills/constraint-driven-development) | [`constraint-driven-development`](skills/constraint-driven-development/SKILL.md) |
| [Content Generation Agent](https://grokbotskills.vercel.app/skills/content-generation-agent) | [`content-generation-agent`](skills/content-generation-agent/SKILL.md) |
| [Context Engineering](https://grokbotskills.vercel.app/skills/context-engineering) | [`context-engineering`](skills/context-engineering/SKILL.md) |
| [Context Repo](https://grokbotskills.vercel.app/skills/context-repo) | [`context-repo`](skills/context-repo/SKILL.md) |
| [Contract Exposure Triage](https://grokbotskills.vercel.app/skills/contract-exposure-triage) | [`contract-exposure-triage`](skills/contract-exposure-triage/SKILL.md) |
| [Contract Playbook Review](https://grokbotskills.vercel.app/skills/contract-playbook-review) | [`contract-playbook-review`](skills/contract-playbook-review/SKILL.md) |
| [Cornell Notes Synthesizer](https://grokbotskills.vercel.app/skills/cornell-notes-synthesizer) | [`cornell-notes-synthesizer`](skills/cornell-notes-synthesizer/SKILL.md) |
| [Cover Letter Writer](https://grokbotskills.vercel.app/skills/cover-letter-writer) | [`cover-letter-writer`](skills/cover-letter-writer/SKILL.md) |
| [Crash Course](https://grokbotskills.vercel.app/skills/crash-course) | [`crash-course`](skills/crash-course/SKILL.md) |
| [Credit From Scratch](https://grokbotskills.vercel.app/skills/credit-from-scratch) | [`credit-from-scratch`](skills/credit-from-scratch/SKILL.md) |
| [Cron Doctor](https://grokbotskills.vercel.app/skills/cron-doctor) | [`cron-doctor`](skills/cron-doctor/SKILL.md) |
| [Cron Scheduler](https://grokbotskills.vercel.app/skills/cron-scheduler) | [`cron-scheduler`](skills/cron-scheduler/SKILL.md) |
| [Cross Document Comparison](https://grokbotskills.vercel.app/skills/cross-document-comparison) | [`cross-document-comparison`](skills/cross-document-comparison/SKILL.md) |
| [Crucible](https://grokbotskills.vercel.app/skills/crucible) | [`crucible`](skills/crucible/SKILL.md) |
| [Crypto Market Data Apis](https://grokbotskills.vercel.app/skills/crypto-market-data-apis) | [`crypto-market-data-apis`](skills/crypto-market-data-apis/SKILL.md) |
| [Crypto Web3 Agent](https://grokbotskills.vercel.app/skills/crypto-web3-agent) | [`crypto-web3-agent`](skills/crypto-web3-agent/SKILL.md) |
| [Csv Analyzer](https://grokbotskills.vercel.app/skills/csv-analyzer) | [`csv-analyzer`](skills/csv-analyzer/SKILL.md) |
| [Data Digest](https://grokbotskills.vercel.app/skills/data-digest) | [`data-digest`](skills/data-digest/SKILL.md) |
| [Data Pipeline Architect](https://grokbotskills.vercel.app/skills/data-pipeline-architect) | [`data-pipeline-architect`](skills/data-pipeline-architect/SKILL.md) |
| [Data Science Agent](https://grokbotskills.vercel.app/skills/data-science-agent) | [`data-science-agent`](skills/data-science-agent/SKILL.md) |
| [Debug Detective](https://grokbotskills.vercel.app/skills/debug-detective) | [`debug-detective`](skills/debug-detective/SKILL.md) |
| [Debugging And Error Recovery](https://grokbotskills.vercel.app/skills/debugging-and-error-recovery) | [`debugging-and-error-recovery`](skills/debugging-and-error-recovery/SKILL.md) |
| [Decision Matrix](https://grokbotskills.vercel.app/skills/decision-matrix) | [`decision-matrix`](skills/decision-matrix/SKILL.md) |
| [Deep Thinking Lenses](https://grokbotskills.vercel.app/skills/deep-thinking-lenses) | [`deep-thinking-lenses`](skills/deep-thinking-lenses/SKILL.md) |
| [Defense In Depth](https://grokbotskills.vercel.app/skills/defense-in-depth) | [`defense-in-depth`](skills/defense-in-depth/SKILL.md) |
| [Demand Letter](https://grokbotskills.vercel.app/skills/demand-letter) | [`demand-letter`](skills/demand-letter/SKILL.md) |
| [Dependabot Config](https://grokbotskills.vercel.app/skills/dependabot-config) | [`dependabot-config`](skills/dependabot-config/SKILL.md) |
| [Dependabot Triage](https://grokbotskills.vercel.app/skills/dependabot-triage) | [`dependabot-triage`](skills/dependabot-triage/SKILL.md) |
| [Dependency Upgrader](https://grokbotskills.vercel.app/skills/dependency-upgrader) | [`dependency-upgrader`](skills/dependency-upgrader/SKILL.md) |
| [Deprecation And Migration](https://grokbotskills.vercel.app/skills/deprecation-and-migration) | [`deprecation-and-migration`](skills/deprecation-and-migration/SKILL.md) |
| [Design Agent](https://grokbotskills.vercel.app/skills/design-agent) | [`design-agent`](skills/design-agent/SKILL.md) |
| [Dev Instantdb](https://grokbotskills.vercel.app/skills/dev-instantdb) | [`dev-instantdb`](skills/dev-instantdb/SKILL.md) |
| [Devops Agent](https://grokbotskills.vercel.app/skills/devops-agent) | [`devops-agent`](skills/devops-agent/SKILL.md) |
| [Diagnosing Superpowers](https://grokbotskills.vercel.app/skills/diagnosing-superpowers) | [`diagnosing-superpowers`](skills/diagnosing-superpowers/SKILL.md) |
| [Difficult Conversation](https://grokbotskills.vercel.app/skills/difficult-conversation) | [`difficult-conversation`](skills/difficult-conversation/SKILL.md) |
| [Discernment Nudge](https://grokbotskills.vercel.app/skills/discernment-nudge) | [`discernment-nudge`](skills/discernment-nudge/SKILL.md) |
| [Dispatching Parallel Agents](https://grokbotskills.vercel.app/skills/dispatching-parallel-agents) | [`dispatching-parallel-agents`](skills/dispatching-parallel-agents/SKILL.md) |
| [Diverse Reasoning Debate](https://grokbotskills.vercel.app/skills/diverse-reasoning-debate) | [`diverse-reasoning-debate`](skills/diverse-reasoning-debate/SKILL.md) |
| [Doc Coauthoring](https://grokbotskills.vercel.app/skills/doc-coauthoring) | [`doc-coauthoring`](skills/doc-coauthoring/SKILL.md) |
| [Dockerfile Pro](https://grokbotskills.vercel.app/skills/dockerfile-pro) | [`dockerfile-pro`](skills/dockerfile-pro/SKILL.md) |
| [Docs Index Keeper](https://grokbotskills.vercel.app/skills/docs-index-keeper) | [`docs-index-keeper`](skills/docs-index-keeper/SKILL.md) |
| [Doctor Visit Prep](https://grokbotskills.vercel.app/skills/doctor-visit-prep) | [`doctor-visit-prep`](skills/doctor-visit-prep/SKILL.md) |
| [Document Chronology](https://grokbotskills.vercel.app/skills/document-chronology) | [`document-chronology`](skills/document-chronology/SKILL.md) |
| [Documentation And Adrs](https://grokbotskills.vercel.app/skills/documentation-and-adrs) | [`documentation-and-adrs`](skills/documentation-and-adrs/SKILL.md) |
| [Docx](https://grokbotskills.vercel.app/skills/docx) | [`docx`](skills/docx/SKILL.md) |
| [Domain Modeling](https://grokbotskills.vercel.app/skills/domain-modeling) | [`domain-modeling`](skills/domain-modeling/SKILL.md) |
| [Doubt Driven Development](https://grokbotskills.vercel.app/skills/doubt-driven-development) | [`doubt-driven-development`](skills/doubt-driven-development/SKILL.md) |
| [Drafty Proof Canvas](https://grokbotskills.vercel.app/skills/drafty-proof-canvas) | [`drafty-proof-canvas`](skills/drafty-proof-canvas/SKILL.md) |
| [Ecommerce Automation Agent](https://grokbotskills.vercel.app/skills/ecommerce-automation-agent) | [`ecommerce-automation-agent`](skills/ecommerce-automation-agent/SKILL.md) |
| [Education Learning Agent](https://grokbotskills.vercel.app/skills/education-learning-agent) | [`education-learning-agent`](skills/education-learning-agent/SKILL.md) |
| [Efficient Code](https://grokbotskills.vercel.app/skills/efficient-code) | [`efficient-code`](skills/efficient-code/SKILL.md) |
| [Email Composer](https://grokbotskills.vercel.app/skills/email-composer) | [`email-composer`](skills/email-composer/SKILL.md) |
| [Emergency Doc Kit](https://grokbotskills.vercel.app/skills/emergency-doc-kit) | [`emergency-doc-kit`](skills/emergency-doc-kit/SKILL.md) |
| [Error Handling Patterns](https://grokbotskills.vercel.app/skills/error-handling-patterns) | [`error-handling-patterns`](skills/error-handling-patterns/SKILL.md) |
| [Event Planner](https://grokbotskills.vercel.app/skills/event-planner) | [`event-planner`](skills/event-planner/SKILL.md) |
| [Excel House Structure](https://grokbotskills.vercel.app/skills/excel-house-structure) | [`excel-house-structure`](skills/excel-house-structure/SKILL.md) |
| [Executing Plans](https://grokbotskills.vercel.app/skills/executing-plans) | [`executing-plans`](skills/executing-plans/SKILL.md) |
| [Expo React Native](https://grokbotskills.vercel.app/skills/expo-react-native) | [`expo-react-native`](skills/expo-react-native/SKILL.md) |
| [Fact Checker](https://grokbotskills.vercel.app/skills/fact-checker) | [`fact-checker`](skills/fact-checker/SKILL.md) |
| [Falsify](https://grokbotskills.vercel.app/skills/falsify) | [`falsify`](skills/falsify/SKILL.md) |
| [Fastapi Best Practices](https://grokbotskills.vercel.app/skills/fastapi-best-practices) | [`fastapi-best-practices`](skills/fastapi-best-practices/SKILL.md) |
| [Feynman Tutor](https://grokbotskills.vercel.app/skills/feynman-tutor) | [`feynman-tutor`](skills/feynman-tutor/SKILL.md) |
| [Ffmpeg](https://grokbotskills.vercel.app/skills/ffmpeg) | [`ffmpeg`](skills/ffmpeg/SKILL.md) |
| [Fill In The Blanks](https://grokbotskills.vercel.app/skills/fill-in-the-blanks) | [`fill-in-the-blanks`](skills/fill-in-the-blanks/SKILL.md) |
| [Fill Music Player](https://grokbotskills.vercel.app/skills/fill-music-player) | [`fill-music-player`](skills/fill-music-player/SKILL.md) |
| [Finishing A Development Branch](https://grokbotskills.vercel.app/skills/finishing-a-development-branch) | [`finishing-a-development-branch`](skills/finishing-a-development-branch/SKILL.md) |
| [Firecrawl](https://grokbotskills.vercel.app/skills/firecrawl) | [`firecrawl`](skills/firecrawl/SKILL.md) |
| [Flashcard Generator](https://grokbotskills.vercel.app/skills/flashcard-generator) | [`flashcard-generator`](skills/flashcard-generator/SKILL.md) |
| [Follow Up Chaser](https://grokbotskills.vercel.app/skills/follow-up-chaser) | [`follow-up-chaser`](skills/follow-up-chaser/SKILL.md) |
| [Formal Appeals](https://grokbotskills.vercel.app/skills/formal-appeals) | [`formal-appeals`](skills/formal-appeals/SKILL.md) |
| [Frontend Design](https://grokbotskills.vercel.app/skills/frontend-design) | [`frontend-design`](skills/frontend-design/SKILL.md) |
| [Frontend Ui Engineering](https://grokbotskills.vercel.app/skills/frontend-ui-engineering) | [`frontend-ui-engineering`](skills/frontend-ui-engineering/SKILL.md) |
| [Gallery](https://grokbotskills.vercel.app/skills/gallery) | [`gallery`](skills/gallery/SKILL.md) |
| [Garmin Watchface](https://grokbotskills.vercel.app/skills/garmin-watchface) | [`garmin-watchface`](skills/garmin-watchface/SKILL.md) |
| [Gdpr Data Mapper](https://grokbotskills.vercel.app/skills/gdpr-data-mapper) | [`gdpr-data-mapper`](skills/gdpr-data-mapper/SKILL.md) |
| [Geminiloop](https://grokbotskills.vercel.app/skills/geminiloop) | [`geminiloop`](skills/geminiloop/SKILL.md) |
| [Generate Directory Md](https://grokbotskills.vercel.app/skills/generate-directory-md) | [`generate-directory-md`](skills/generate-directory-md/SKILL.md) |
| [Generator Evaluator Loop](https://grokbotskills.vercel.app/skills/generator-evaluator-loop) | [`generator-evaluator-loop`](skills/generator-evaluator-loop/SKILL.md) |
| [Gh Cli](https://grokbotskills.vercel.app/skills/gh-cli) | [`gh-cli`](skills/gh-cli/SKILL.md) |
| [Gift Advisor](https://grokbotskills.vercel.app/skills/gift-advisor) | [`gift-advisor`](skills/gift-advisor/SKILL.md) |
| [Git Commit](https://grokbotskills.vercel.app/skills/git-commit) | [`git-commit`](skills/git-commit/SKILL.md) |
| [Git Workflow](https://grokbotskills.vercel.app/skills/git-workflow) | [`git-workflow`](skills/git-workflow/SKILL.md) |
| [Git Workflow And Versioning](https://grokbotskills.vercel.app/skills/git-workflow-and-versioning) | [`git-workflow-and-versioning`](skills/git-workflow-and-versioning/SKILL.md) |
| [Github Actions Builder](https://grokbotskills.vercel.app/skills/github-actions-builder) | [`github-actions-builder`](skills/github-actions-builder/SKILL.md) |
| [Github Issue Forms](https://grokbotskills.vercel.app/skills/github-issue-forms) | [`github-issue-forms`](skills/github-issue-forms/SKILL.md) |
| [Github Mobile](https://grokbotskills.vercel.app/skills/github-mobile) | [`github-mobile`](skills/github-mobile/SKILL.md) |
| [Github Repo Automation](https://grokbotskills.vercel.app/skills/github-repo-automation) | [`github-repo-automation`](skills/github-repo-automation/SKILL.md) |
| [Go Dependency Direction](https://grokbotskills.vercel.app/skills/go-dependency-direction) | [`go-dependency-direction`](skills/go-dependency-direction/SKILL.md) |
| [Goal Verifier](https://grokbotskills.vercel.app/skills/goal-verifier) | [`goal-verifier`](skills/goal-verifier/SKILL.md) |
| [Grill Me](https://grokbotskills.vercel.app/skills/grill-me) | [`grill-me`](skills/grill-me/SKILL.md) |
| [Grok Skill Template](https://grokbotskills.vercel.app/skills/grok-skill-template) | [`grok-skill-template`](skills/grok-skill-template/SKILL.md) |
| [Grok Skills Install](https://grokbotskills.vercel.app/skills/grok-skills-install) | [`grok-skills-install`](skills/grok-skills-install/SKILL.md) |
| [Guided Skill Demo](https://grokbotskills.vercel.app/skills/guided-skill-demo) | [`guided-skill-demo`](skills/guided-skill-demo/SKILL.md) |
| [Habit Builder](https://grokbotskills.vercel.app/skills/habit-builder) | [`habit-builder`](skills/habit-builder/SKILL.md) |
| [Hackingtool Guide](https://grokbotskills.vercel.app/skills/hackingtool-guide) | [`hackingtool-guide`](skills/hackingtool-guide/SKILL.md) |
| [Hitl Approver](https://grokbotskills.vercel.app/skills/hitl-approver) | [`hitl-approver`](skills/hitl-approver/SKILL.md) |
| [Hypotheticals Counterfactuals](https://grokbotskills.vercel.app/skills/hypotheticals-counterfactuals) | [`hypotheticals-counterfactuals`](skills/hypotheticals-counterfactuals/SKILL.md) |
| [Idea Autopsy](https://grokbotskills.vercel.app/skills/idea-autopsy) | [`idea-autopsy`](skills/idea-autopsy/SKILL.md) |
| [Idea Refine](https://grokbotskills.vercel.app/skills/idea-refine) | [`idea-refine`](skills/idea-refine/SKILL.md) |
| [Imagemagick](https://grokbotskills.vercel.app/skills/imagemagick) | [`imagemagick`](skills/imagemagick/SKILL.md) |
| [Incident Postmortem](https://grokbotskills.vercel.app/skills/incident-postmortem) | [`incident-postmortem`](skills/incident-postmortem/SKILL.md) |
| [Incremental Implementation](https://grokbotskills.vercel.app/skills/incremental-implementation) | [`incremental-implementation`](skills/incremental-implementation/SKILL.md) |
| [Infer Static Analysis](https://grokbotskills.vercel.app/skills/infer-static-analysis) | [`infer-static-analysis`](skills/infer-static-analysis/SKILL.md) |
| [Informational Interview Prep](https://grokbotskills.vercel.app/skills/informational-interview-prep) | [`informational-interview-prep`](skills/informational-interview-prep/SKILL.md) |
| [Intentkit Tool Review](https://grokbotskills.vercel.app/skills/intentkit-tool-review) | [`intentkit-tool-review`](skills/intentkit-tool-review/SKILL.md) |
| [Internal Comms](https://grokbotskills.vercel.app/skills/internal-comms) | [`internal-comms`](skills/internal-comms/SKILL.md) |
| [Interview Me](https://grokbotskills.vercel.app/skills/interview-me) | [`interview-me`](skills/interview-me/SKILL.md) |
| [Interview Prep](https://grokbotskills.vercel.app/skills/interview-prep) | [`interview-prep`](skills/interview-prep/SKILL.md) |
| [Java Algorithms](https://grokbotskills.vercel.app/skills/java-algorithms) | [`java-algorithms`](skills/java-algorithms/SKILL.md) |
| [Java Algorithms Reference](https://grokbotskills.vercel.app/skills/java-algorithms-reference) | [`java-algorithms-reference`](skills/java-algorithms-reference/SKILL.md) |
| [Java Audio Filters](https://grokbotskills.vercel.app/skills/java-audio-filters) | [`java-audio-filters`](skills/java-audio-filters/SKILL.md) |
| [Java Ci Quality Workflows](https://grokbotskills.vercel.app/skills/java-ci-quality-workflows) | [`java-ci-quality-workflows`](skills/java-ci-quality-workflows/SKILL.md) |
| [Java Maven Ci](https://grokbotskills.vercel.app/skills/java-maven-ci) | [`java-maven-ci`](skills/java-maven-ci/SKILL.md) |
| [Job Description Writer](https://grokbotskills.vercel.app/skills/job-description-writer) | [`job-description-writer`](skills/job-description-writer/SKILL.md) |
| [Json Schema Author](https://grokbotskills.vercel.app/skills/json-schema-author) | [`json-schema-author`](skills/json-schema-author/SKILL.md) |
| [Kubernetes Manifest Author](https://grokbotskills.vercel.app/skills/kubernetes-manifest-author) | [`kubernetes-manifest-author`](skills/kubernetes-manifest-author/SKILL.md) |
| [Language Tutor](https://grokbotskills.vercel.app/skills/language-tutor) | [`language-tutor`](skills/language-tutor/SKILL.md) |
| [Lease Decoder](https://grokbotskills.vercel.app/skills/lease-decoder) | [`lease-decoder`](skills/lease-decoder/SKILL.md) |
| [Lekker Review](https://grokbotskills.vercel.app/skills/lekker-review) | [`lekker-review`](skills/lekker-review/SKILL.md) |
| [Llm Evals And Guardrails](https://grokbotskills.vercel.app/skills/llm-evals-and-guardrails) | [`llm-evals-and-guardrails`](skills/llm-evals-and-guardrails/SKILL.md) |
| [Long Horizon Context](https://grokbotskills.vercel.app/skills/long-horizon-context) | [`long-horizon-context`](skills/long-horizon-context/SKILL.md) |
| [Lxml Xxe Hardening](https://grokbotskills.vercel.app/skills/lxml-xxe-hardening) | [`lxml-xxe-hardening`](skills/lxml-xxe-hardening/SKILL.md) |
| [Macos Menubar App](https://grokbotskills.vercel.app/skills/macos-menubar-app) | [`macos-menubar-app`](skills/macos-menubar-app/SKILL.md) |
| [Managed Agents](https://grokbotskills.vercel.app/skills/managed-agents) | [`managed-agents`](skills/managed-agents/SKILL.md) |
| [Market Research Oracle](https://grokbotskills.vercel.app/skills/market-research-oracle) | [`market-research-oracle`](skills/market-research-oracle/SKILL.md) |
| [Marketing Aeo](https://grokbotskills.vercel.app/skills/marketing-aeo) | [`marketing-aeo`](skills/marketing-aeo/SKILL.md) |
| [Marketing Ai Crawler](https://grokbotskills.vercel.app/skills/marketing-ai-crawler) | [`marketing-ai-crawler`](skills/marketing-ai-crawler/SKILL.md) |
| [Marketing Automation Agent](https://grokbotskills.vercel.app/skills/marketing-automation-agent) | [`marketing-automation-agent`](skills/marketing-automation-agent/SKILL.md) |
| [Marketing Keyword Data](https://grokbotskills.vercel.app/skills/marketing-keyword-data) | [`marketing-keyword-data`](skills/marketing-keyword-data/SKILL.md) |
| [Marketing Reddit](https://grokbotskills.vercel.app/skills/marketing-reddit) | [`marketing-reddit`](skills/marketing-reddit/SKILL.md) |
| [Marketing Serp](https://grokbotskills.vercel.app/skills/marketing-serp) | [`marketing-serp`](skills/marketing-serp/SKILL.md) |
| [Marketing X](https://grokbotskills.vercel.app/skills/marketing-x) | [`marketing-x`](skills/marketing-x/SKILL.md) |
| [Marketing Youtube Mine](https://grokbotskills.vercel.app/skills/marketing-youtube-mine) | [`marketing-youtube-mine`](skills/marketing-youtube-mine/SKILL.md) |
| [Marketing Youtube Transcribe](https://grokbotskills.vercel.app/skills/marketing-youtube-transcribe) | [`marketing-youtube-transcribe`](skills/marketing-youtube-transcribe/SKILL.md) |
| [Mcp Builder](https://grokbotskills.vercel.app/skills/mcp-builder) | [`mcp-builder`](skills/mcp-builder/SKILL.md) |
| [Meal Plan Builder](https://grokbotskills.vercel.app/skills/meal-plan-builder) | [`meal-plan-builder`](skills/meal-plan-builder/SKILL.md) |
| [Media Icon Search](https://grokbotskills.vercel.app/skills/media-icon-search) | [`media-icon-search`](skills/media-icon-search/SKILL.md) |
| [Media Image Gen](https://grokbotskills.vercel.app/skills/media-image-gen) | [`media-image-gen`](skills/media-image-gen/SKILL.md) |
| [Media Video Gen](https://grokbotskills.vercel.app/skills/media-video-gen) | [`media-video-gen`](skills/media-video-gen/SKILL.md) |
| [Medical Bill Decoder](https://grokbotskills.vercel.app/skills/medical-bill-decoder) | [`medical-bill-decoder`](skills/medical-bill-decoder/SKILL.md) |
| [Meeting Minutes](https://grokbotskills.vercel.app/skills/meeting-minutes) | [`meeting-minutes`](skills/meeting-minutes/SKILL.md) |
| [Meeting Summarizer](https://grokbotskills.vercel.app/skills/meeting-summarizer) | [`meeting-summarizer`](skills/meeting-summarizer/SKILL.md) |
| [Meme Code Hybrids](https://grokbotskills.vercel.app/skills/meme-code-hybrids) | [`meme-code-hybrids`](skills/meme-code-hybrids/SKILL.md) |
| [Mermaid Diagram Builder](https://grokbotskills.vercel.app/skills/mermaid-diagram-builder) | [`mermaid-diagram-builder`](skills/mermaid-diagram-builder/SKILL.md) |
| [Model Api Reference](https://grokbotskills.vercel.app/skills/model-api-reference) | [`model-api-reference`](skills/model-api-reference/SKILL.md) |
| [Morning Routine](https://grokbotskills.vercel.app/skills/morning-routine) | [`morning-routine`](skills/morning-routine/SKILL.md) |
| [Moving House Checklist](https://grokbotskills.vercel.app/skills/moving-house-checklist) | [`moving-house-checklist`](skills/moving-house-checklist/SKILL.md) |
| [Multi Document Qa](https://grokbotskills.vercel.app/skills/multi-document-qa) | [`multi-document-qa`](skills/multi-document-qa/SKILL.md) |
| [Music To Plex](https://grokbotskills.vercel.app/skills/music-to-plex) | [`music-to-plex`](skills/music-to-plex/SKILL.md) |
| [Mvp Oneshot](https://grokbotskills.vercel.app/skills/mvp-oneshot) | [`mvp-oneshot`](skills/mvp-oneshot/SKILL.md) |
| [Nextjs Fullstack](https://grokbotskills.vercel.app/skills/nextjs-fullstack) | [`nextjs-fullstack`](skills/nextjs-fullstack/SKILL.md) |
| [Nginx Config Pro](https://grokbotskills.vercel.app/skills/nginx-config-pro) | [`nginx-config-pro`](skills/nginx-config-pro/SKILL.md) |
| [Notes To Mindmap](https://grokbotskills.vercel.app/skills/notes-to-mindmap) | [`notes-to-mindmap`](skills/notes-to-mindmap/SKILL.md) |
| [Notion To Affine Migration](https://grokbotskills.vercel.app/skills/notion-to-affine-migration) | [`notion-to-affine-migration`](skills/notion-to-affine-migration/SKILL.md) |
| [Observability And Instrumentation](https://grokbotskills.vercel.app/skills/observability-and-instrumentation) | [`observability-and-instrumentation`](skills/observability-and-instrumentation/SKILL.md) |
| [Observability Setup](https://grokbotskills.vercel.app/skills/observability-setup) | [`observability-setup`](skills/observability-setup/SKILL.md) |
| [Obsidian Pr Sync](https://grokbotskills.vercel.app/skills/obsidian-pr-sync) | [`obsidian-pr-sync`](skills/obsidian-pr-sync/SKILL.md) |
| [Obsidian Task Rollover](https://grokbotskills.vercel.app/skills/obsidian-task-rollover) | [`obsidian-task-rollover`](skills/obsidian-task-rollover/SKILL.md) |
| [Okr Writer](https://grokbotskills.vercel.app/skills/okr-writer) | [`okr-writer`](skills/okr-writer/SKILL.md) |
| [One Pager And Sop Builder](https://grokbotskills.vercel.app/skills/one-pager-and-sop-builder) | [`one-pager-and-sop-builder`](skills/one-pager-and-sop-builder/SKILL.md) |
| [Open Source Publisher](https://grokbotskills.vercel.app/skills/open-source-publisher) | [`open-source-publisher`](skills/open-source-publisher/SKILL.md) |
| [Opportunity Solution Tree](https://grokbotskills.vercel.app/skills/opportunity-solution-tree) | [`opportunity-solution-tree`](skills/opportunity-solution-tree/SKILL.md) |
| [Pandas Data Cleaning](https://grokbotskills.vercel.app/skills/pandas-data-cleaning) | [`pandas-data-cleaning`](skills/pandas-data-cleaning/SKILL.md) |
| [Paper Critical Read And Update](https://grokbotskills.vercel.app/skills/paper-critical-read-and-update) | [`paper-critical-read-and-update`](skills/paper-critical-read-and-update/SKILL.md) |
| [Pay Stub Decoder](https://grokbotskills.vercel.app/skills/pay-stub-decoder) | [`pay-stub-decoder`](skills/pay-stub-decoder/SKILL.md) |
| [Pdf](https://grokbotskills.vercel.app/skills/pdf) | [`pdf`](skills/pdf/SKILL.md) |
| [Performance Optimization](https://grokbotskills.vercel.app/skills/performance-optimization) | [`performance-optimization`](skills/performance-optimization/SKILL.md) |
| [Performance Profiler](https://grokbotskills.vercel.app/skills/performance-profiler) | [`performance-profiler`](skills/performance-profiler/SKILL.md) |
| [Personal Budget Planner](https://grokbotskills.vercel.app/skills/personal-budget-planner) | [`personal-budget-planner`](skills/personal-budget-planner/SKILL.md) |
| [Perspective Council](https://grokbotskills.vercel.app/skills/perspective-council) | [`perspective-council`](skills/perspective-council/SKILL.md) |
| [Phone First Job Applications](https://grokbotskills.vercel.app/skills/phone-first-job-applications) | [`phone-first-job-applications`](skills/phone-first-job-applications/SKILL.md) |
| [Photo To Document](https://grokbotskills.vercel.app/skills/photo-to-document) | [`photo-to-document`](skills/photo-to-document/SKILL.md) |
| [Physics Simulation](https://grokbotskills.vercel.app/skills/physics-simulation) | [`physics-simulation`](skills/physics-simulation/SKILL.md) |
| [Physics Simulation Engine](https://grokbotskills.vercel.app/skills/physics-simulation-engine) | [`physics-simulation-engine`](skills/physics-simulation-engine/SKILL.md) |
| [Planning And Task Breakdown](https://grokbotskills.vercel.app/skills/planning-and-task-breakdown) | [`planning-and-task-breakdown`](skills/planning-and-task-breakdown/SKILL.md) |
| [Platform Admin And Operations](https://grokbotskills.vercel.app/skills/platform-admin-and-operations) | [`platform-admin-and-operations`](skills/platform-admin-and-operations/SKILL.md) |
| [Postmortem](https://grokbotskills.vercel.app/skills/postmortem) | [`postmortem`](skills/postmortem/SKILL.md) |
| [Pptx](https://grokbotskills.vercel.app/skills/pptx) | [`pptx`](skills/pptx/SKILL.md) |
| [Pr Description Writer](https://grokbotskills.vercel.app/skills/pr-description-writer) | [`pr-description-writer`](skills/pr-description-writer/SKILL.md) |
| [Pr Finalize](https://grokbotskills.vercel.app/skills/pr-finalize) | [`pr-finalize`](skills/pr-finalize/SKILL.md) |
| [Pr Finalize Complete](https://grokbotskills.vercel.app/skills/pr-finalize-complete) | [`pr-finalize-complete`](skills/pr-finalize-complete/SKILL.md) |
| [Pr To Green](https://grokbotskills.vercel.app/skills/pr-to-green) | [`pr-to-green`](skills/pr-to-green/SKILL.md) |
| [Pre Ship Gate](https://grokbotskills.vercel.app/skills/pre-ship-gate) | [`pre-ship-gate`](skills/pre-ship-gate/SKILL.md) |
| [Precedent Capture](https://grokbotskills.vercel.app/skills/precedent-capture) | [`precedent-capture`](skills/precedent-capture/SKILL.md) |
| [Presentation Builder](https://grokbotskills.vercel.app/skills/presentation-builder) | [`presentation-builder`](skills/presentation-builder/SKILL.md) |
| [Product Builder](https://grokbotskills.vercel.app/skills/product-builder) | [`product-builder`](skills/product-builder/SKILL.md) |
| [Product Requirements Doc](https://grokbotskills.vercel.app/skills/product-requirements-doc) | [`product-requirements-doc`](skills/product-requirements-doc/SKILL.md) |
| [Productivity Automation Agent](https://grokbotskills.vercel.app/skills/productivity-automation-agent) | [`productivity-automation-agent`](skills/productivity-automation-agent/SKILL.md) |
| [Project Grok Md](https://grokbotskills.vercel.app/skills/project-grok-md) | [`project-grok-md`](skills/project-grok-md/SKILL.md) |
| [Project Planner](https://grokbotskills.vercel.app/skills/project-planner) | [`project-planner`](skills/project-planner/SKILL.md) |
| [Project Structure Check](https://grokbotskills.vercel.app/skills/project-structure-check) | [`project-structure-check`](skills/project-structure-check/SKILL.md) |
| [Prompt Caching And Cost](https://grokbotskills.vercel.app/skills/prompt-caching-and-cost) | [`prompt-caching-and-cost`](skills/prompt-caching-and-cost/SKILL.md) |
| [Prompt Engineer](https://grokbotskills.vercel.app/skills/prompt-engineer) | [`prompt-engineer`](skills/prompt-engineer/SKILL.md) |
| [Promptctl](https://grokbotskills.vercel.app/skills/promptctl) | [`promptctl`](skills/promptctl/SKILL.md) |
| [Proofreader](https://grokbotskills.vercel.app/skills/proofreader) | [`proofreader`](skills/proofreader/SKILL.md) |
| [Public Speaking Coach](https://grokbotskills.vercel.app/skills/public-speaking-coach) | [`public-speaking-coach`](skills/public-speaking-coach/SKILL.md) |
| [Qodoloop](https://grokbotskills.vercel.app/skills/qodoloop) | [`qodoloop`](skills/qodoloop/SKILL.md) |
| [Rag Pipeline Designer](https://grokbotskills.vercel.app/skills/rag-pipeline-designer) | [`rag-pipeline-designer`](skills/rag-pipeline-designer/SKILL.md) |
| [Readme Generator](https://grokbotskills.vercel.app/skills/readme-generator) | [`readme-generator`](skills/readme-generator/SKILL.md) |
| [Real Time Research](https://grokbotskills.vercel.app/skills/real-time-research) | [`real-time-research`](skills/real-time-research/SKILL.md) |
| [Receiving Code Review](https://grokbotskills.vercel.app/skills/receiving-code-review) | [`receiving-code-review`](skills/receiving-code-review/SKILL.md) |
| [Refactoring Guide](https://grokbotskills.vercel.app/skills/refactoring-guide) | [`refactoring-guide`](skills/refactoring-guide/SKILL.md) |
| [Reference Letter](https://grokbotskills.vercel.app/skills/reference-letter) | [`reference-letter`](skills/reference-letter/SKILL.md) |
| [Regex Architect](https://grokbotskills.vercel.app/skills/regex-architect) | [`regex-architect`](skills/regex-architect/SKILL.md) |
| [Relay](https://grokbotskills.vercel.app/skills/relay) | [`relay`](skills/relay/SKILL.md) |
| [Release Day](https://grokbotskills.vercel.app/skills/release-day) | [`release-day`](skills/release-day/SKILL.md) |
| [Release Notes Writer](https://grokbotskills.vercel.app/skills/release-notes-writer) | [`release-notes-writer`](skills/release-notes-writer/SKILL.md) |
| [Rental Search](https://grokbotskills.vercel.app/skills/rental-search) | [`rental-search`](skills/rental-search/SKILL.md) |
| [Repair Request Escalation](https://grokbotskills.vercel.app/skills/repair-request-escalation) | [`repair-request-escalation`](skills/repair-request-escalation/SKILL.md) |
| [Requesting Code Review](https://grokbotskills.vercel.app/skills/requesting-code-review) | [`requesting-code-review`](skills/requesting-code-review/SKILL.md) |
| [Resume Writer](https://grokbotskills.vercel.app/skills/resume-writer) | [`resume-writer`](skills/resume-writer/SKILL.md) |
| [Retro Analysis](https://grokbotskills.vercel.app/skills/retro-analysis) | [`retro-analysis`](skills/retro-analysis/SKILL.md) |
| [Review Past Performance](https://grokbotskills.vercel.app/skills/review-past-performance) | [`review-past-performance`](skills/review-past-performance/SKILL.md) |
| [Roommate Agreement](https://grokbotskills.vercel.app/skills/roommate-agreement) | [`roommate-agreement`](skills/roommate-agreement/SKILL.md) |
| [Root Cause Tracing](https://grokbotskills.vercel.app/skills/root-cause-tracing) | [`root-cause-tracing`](skills/root-cause-tracing/SKILL.md) |
| [Rowbotham Application](https://grokbotskills.vercel.app/skills/rowbotham-application) | [`rowbotham-application`](skills/rowbotham-application/SKILL.md) |
| [Salary Negotiator](https://grokbotskills.vercel.app/skills/salary-negotiator) | [`salary-negotiator`](skills/salary-negotiator/SKILL.md) |
| [Scam Message Decoder](https://grokbotskills.vercel.app/skills/scam-message-decoder) | [`scam-message-decoder`](skills/scam-message-decoder/SKILL.md) |
| [Search Console Indexing Audit](https://grokbotskills.vercel.app/skills/search-console-indexing-audit) | [`search-console-indexing-audit`](skills/search-console-indexing-audit/SKILL.md) |
| [Secrets Manager](https://grokbotskills.vercel.app/skills/secrets-manager) | [`secrets-manager`](skills/secrets-manager/SKILL.md) |
| [Secure Code Review](https://grokbotskills.vercel.app/skills/secure-code-review) | [`secure-code-review`](skills/secure-code-review/SKILL.md) |
| [Secure Password Policy](https://grokbotskills.vercel.app/skills/secure-password-policy) | [`secure-password-policy`](skills/secure-password-policy/SKILL.md) |
| [Security And Hardening](https://grokbotskills.vercel.app/skills/security-and-hardening) | [`security-and-hardening`](skills/security-and-hardening/SKILL.md) |
| [Security Auditor](https://grokbotskills.vercel.app/skills/security-auditor) | [`security-auditor`](skills/security-auditor/SKILL.md) |
| [Security Compliance Agent](https://grokbotskills.vercel.app/skills/security-compliance-agent) | [`security-compliance-agent`](skills/security-compliance-agent/SKILL.md) |
| [Security Compliance Audit](https://grokbotskills.vercel.app/skills/security-compliance-audit) | [`security-compliance-audit`](skills/security-compliance-audit/SKILL.md) |
| [Self Critique](https://grokbotskills.vercel.app/skills/self-critique) | [`self-critique`](skills/self-critique/SKILL.md) |
| [Self Directed Growth](https://grokbotskills.vercel.app/skills/self-directed-growth) | [`self-directed-growth`](skills/self-directed-growth/SKILL.md) |
| [Semantic Release Beta](https://grokbotskills.vercel.app/skills/semantic-release-beta) | [`semantic-release-beta`](skills/semantic-release-beta/SKILL.md) |
| [Session Handoff Notes](https://grokbotskills.vercel.app/skills/session-handoff-notes) | [`session-handoff-notes`](skills/session-handoff-notes/SKILL.md) |
| [Shared Knowledge Artifact](https://grokbotskills.vercel.app/skills/shared-knowledge-artifact) | [`shared-knowledge-artifact`](skills/shared-knowledge-artifact/SKILL.md) |
| [Shipping And Launch](https://grokbotskills.vercel.app/skills/shipping-and-launch) | [`shipping-and-launch`](skills/shipping-and-launch/SKILL.md) |
| [Skill Budget Audit](https://grokbotskills.vercel.app/skills/skill-budget-audit) | [`skill-budget-audit`](skills/skill-budget-audit/SKILL.md) |
| [Skill Builder](https://grokbotskills.vercel.app/skills/skill-builder) | [`skill-builder`](skills/skill-builder/SKILL.md) |
| [Skill Creator](https://grokbotskills.vercel.app/skills/skill-creator) | [`skill-creator`](skills/skill-creator/SKILL.md) |
| [Skill Graphs](https://grokbotskills.vercel.app/skills/skill-graphs) | [`skill-graphs`](skills/skill-graphs/SKILL.md) |
| [Skill Security Audit](https://grokbotskills.vercel.app/skills/skill-security-audit) | [`skill-security-audit`](skills/skill-security-audit/SKILL.md) |
| [Skill Transfer Check](https://grokbotskills.vercel.app/skills/skill-transfer-check) | [`skill-transfer-check`](skills/skill-transfer-check/SKILL.md) |
| [Skill Tuning Loop](https://grokbotskills.vercel.app/skills/skill-tuning-loop) | [`skill-tuning-loop`](skills/skill-tuning-loop/SKILL.md) |
| [Skill Version Diff](https://grokbotskills.vercel.app/skills/skill-version-diff) | [`skill-version-diff`](skills/skill-version-diff/SKILL.md) |
| [Slack Gif Creator](https://grokbotskills.vercel.app/skills/slack-gif-creator) | [`slack-gif-creator`](skills/slack-gif-creator/SKILL.md) |
| [Socratic Reframer](https://grokbotskills.vercel.app/skills/socratic-reframer) | [`socratic-reframer`](skills/socratic-reframer/SKILL.md) |
| [Source Driven Development](https://grokbotskills.vercel.app/skills/source-driven-development) | [`source-driven-development`](skills/source-driven-development/SKILL.md) |
| [Spec Driven Development](https://grokbotskills.vercel.app/skills/spec-driven-development) | [`spec-driven-development`](skills/spec-driven-development/SKILL.md) |
| [Sql Optimizer](https://grokbotskills.vercel.app/skills/sql-optimizer) | [`sql-optimizer`](skills/sql-optimizer/SKILL.md) |
| [Sql Performance Audit](https://grokbotskills.vercel.app/skills/sql-performance-audit) | [`sql-performance-audit`](skills/sql-performance-audit/SKILL.md) |
| [Sql Schema Designer](https://grokbotskills.vercel.app/skills/sql-schema-designer) | [`sql-schema-designer`](skills/sql-schema-designer/SKILL.md) |
| [Stale Issues Prs](https://grokbotskills.vercel.app/skills/stale-issues-prs) | [`stale-issues-prs`](skills/stale-issues-prs/SKILL.md) |
| [Starter Rules](https://grokbotskills.vercel.app/skills/starter-rules) | [`starter-rules`](skills/starter-rules/SKILL.md) |
| [Store Listing Copy](https://grokbotskills.vercel.app/skills/store-listing-copy) | [`store-listing-copy`](skills/store-listing-copy/SKILL.md) |
| [Structured Outputs And Citations](https://grokbotskills.vercel.app/skills/structured-outputs-and-citations) | [`structured-outputs-and-citations`](skills/structured-outputs-and-citations/SKILL.md) |
| [Study Plan Builder](https://grokbotskills.vercel.app/skills/study-plan-builder) | [`study-plan-builder`](skills/study-plan-builder/SKILL.md) |
| [Subagent Driven Development](https://grokbotskills.vercel.app/skills/subagent-driven-development) | [`subagent-driven-development`](skills/subagent-driven-development/SKILL.md) |
| [Supabase Auth](https://grokbotskills.vercel.app/skills/supabase-auth) | [`supabase-auth`](skills/supabase-auth/SKILL.md) |
| [Swot Analyzer](https://grokbotskills.vercel.app/skills/swot-analyzer) | [`swot-analyzer`](skills/swot-analyzer/SKILL.md) |
| [System Disk Cleanup](https://grokbotskills.vercel.app/skills/system-disk-cleanup) | [`system-disk-cleanup`](skills/system-disk-cleanup/SKILL.md) |
| [System Memory Cleanup](https://grokbotskills.vercel.app/skills/system-memory-cleanup) | [`system-memory-cleanup`](skills/system-memory-cleanup/SKILL.md) |
| [Systematic Debugging](https://grokbotskills.vercel.app/skills/systematic-debugging) | [`systematic-debugging`](skills/systematic-debugging/SKILL.md) |
| [Tailwind Shadcn](https://grokbotskills.vercel.app/skills/tailwind-shadcn) | [`tailwind-shadcn`](skills/tailwind-shadcn/SKILL.md) |
| [Teach](https://grokbotskills.vercel.app/skills/teach) | [`teach`](skills/teach/SKILL.md) |
| [Technical Writer](https://grokbotskills.vercel.app/skills/technical-writer) | [`technical-writer`](skills/technical-writer/SKILL.md) |
| [Template Skill](https://grokbotskills.vercel.app/skills/template-skill) | [`template-skill`](skills/template-skill/SKILL.md) |
| [Tenant Rights Explainer](https://grokbotskills.vercel.app/skills/tenant-rights-explainer) | [`tenant-rights-explainer`](skills/tenant-rights-explainer/SKILL.md) |
| [Terraform Module Author](https://grokbotskills.vercel.app/skills/terraform-module-author) | [`terraform-module-author`](skills/terraform-module-author/SKILL.md) |
| [Test Driven Development](https://grokbotskills.vercel.app/skills/test-driven-development) | [`test-driven-development`](skills/test-driven-development/SKILL.md) |
| [Testing Anti Patterns](https://grokbotskills.vercel.app/skills/testing-anti-patterns) | [`testing-anti-patterns`](skills/testing-anti-patterns/SKILL.md) |
| [Testing Automation Agent](https://grokbotskills.vercel.app/skills/testing-automation-agent) | [`testing-automation-agent`](skills/testing-automation-agent/SKILL.md) |
| [Theme Factory](https://grokbotskills.vercel.app/skills/theme-factory) | [`theme-factory`](skills/theme-factory/SKILL.md) |
| [Think Argument Mapping](https://grokbotskills.vercel.app/skills/think-argument-mapping) | [`think-argument-mapping`](skills/think-argument-mapping/SKILL.md) |
| [Think Causal Loop Diagrams](https://grokbotskills.vercel.app/skills/think-causal-loop-diagrams) | [`think-causal-loop-diagrams`](skills/think-causal-loop-diagrams/SKILL.md) |
| [Think Contradiction Resolution](https://grokbotskills.vercel.app/skills/think-contradiction-resolution) | [`think-contradiction-resolution`](skills/think-contradiction-resolution/SKILL.md) |
| [Think Interest Based Negotiation](https://grokbotskills.vercel.app/skills/think-interest-based-negotiation) | [`think-interest-based-negotiation`](skills/think-interest-based-negotiation/SKILL.md) |
| [Think Natural Frequency Bayesian](https://grokbotskills.vercel.app/skills/think-natural-frequency-bayesian) | [`think-natural-frequency-bayesian`](skills/think-natural-frequency-bayesian/SKILL.md) |
| [Think Parallel Perspectives Review](https://grokbotskills.vercel.app/skills/think-parallel-perspectives-review) | [`think-parallel-perspectives-review`](skills/think-parallel-perspectives-review/SKILL.md) |
| [Think Process Tracing](https://grokbotskills.vercel.app/skills/think-process-tracing) | [`think-process-tracing`](skills/think-process-tracing/SKILL.md) |
| [Think Stocks And Flows Reasoning](https://grokbotskills.vercel.app/skills/think-stocks-and-flows-reasoning) | [`think-stocks-and-flows-reasoning`](skills/think-stocks-and-flows-reasoning/SKILL.md) |
| [Think Walton Argumentation Schemes](https://grokbotskills.vercel.app/skills/think-walton-argumentation-schemes) | [`think-walton-argumentation-schemes`](skills/think-walton-argumentation-schemes/SKILL.md) |
| [Thinking And Effort](https://grokbotskills.vercel.app/skills/thinking-and-effort) | [`thinking-and-effort`](skills/thinking-and-effort/SKILL.md) |
| [Threat Modeler](https://grokbotskills.vercel.app/skills/threat-modeler) | [`threat-modeler`](skills/threat-modeler/SKILL.md) |
| [Tool Use Design](https://grokbotskills.vercel.app/skills/tool-use-design) | [`tool-use-design`](skills/tool-use-design/SKILL.md) |
| [Translator](https://grokbotskills.vercel.app/skills/translator) | [`translator`](skills/translator/SKILL.md) |
| [Trip Planner](https://grokbotskills.vercel.app/skills/trip-planner) | [`trip-planner`](skills/trip-planner/SKILL.md) |
| [Unarchive And Decode](https://grokbotskills.vercel.app/skills/unarchive-and-decode) | [`unarchive-and-decode`](skills/unarchive-and-decode/SKILL.md) |
| [Unit Test Author](https://grokbotskills.vercel.app/skills/unit-test-author) | [`unit-test-author`](skills/unit-test-author/SKILL.md) |
| [Unslop](https://grokbotskills.vercel.app/skills/unslop) | [`unslop`](skills/unslop/SKILL.md) |
| [User Story Writer](https://grokbotskills.vercel.app/skills/user-story-writer) | [`user-story-writer`](skills/user-story-writer/SKILL.md) |
| [Using Agent Skills](https://grokbotskills.vercel.app/skills/using-agent-skills) | [`using-agent-skills`](skills/using-agent-skills/SKILL.md) |
| [Using Git Worktrees](https://grokbotskills.vercel.app/skills/using-git-worktrees) | [`using-git-worktrees`](skills/using-git-worktrees/SKILL.md) |
| [Using Superpowers](https://grokbotskills.vercel.app/skills/using-superpowers) | [`using-superpowers`](skills/using-superpowers/SKILL.md) |
| [Using Tmux For Interactive Commands](https://grokbotskills.vercel.app/skills/using-tmux-for-interactive-commands) | [`using-tmux-for-interactive-commands`](skills/using-tmux-for-interactive-commands/SKILL.md) |
| [Verification Before Completion](https://grokbotskills.vercel.app/skills/verification-before-completion) | [`verification-before-completion`](skills/verification-before-completion/SKILL.md) |
| [Veto Routing](https://grokbotskills.vercel.app/skills/veto-routing) | [`veto-routing`](skills/veto-routing/SKILL.md) |
| [Video Knowledge Extractor](https://grokbotskills.vercel.app/skills/video-knowledge-extractor) | [`video-knowledge-extractor`](skills/video-knowledge-extractor/SKILL.md) |
| [Video To Skills](https://grokbotskills.vercel.app/skills/video-to-skills) | [`video-to-skills`](skills/video-to-skills/SKILL.md) |
| [Vinted Listing](https://grokbotskills.vercel.app/skills/vinted-listing) | [`vinted-listing`](skills/vinted-listing/SKILL.md) |
| [Viral Launch](https://grokbotskills.vercel.app/skills/viral-launch) | [`viral-launch`](skills/viral-launch/SKILL.md) |
| [Vision Pdf And Files Api](https://grokbotskills.vercel.app/skills/vision-pdf-and-files-api) | [`vision-pdf-and-files-api`](skills/vision-pdf-and-files-api/SKILL.md) |
| [Vulnerability Triage](https://grokbotskills.vercel.app/skills/vulnerability-triage) | [`vulnerability-triage`](skills/vulnerability-triage/SKILL.md) |
| [Web Artifacts Builder](https://grokbotskills.vercel.app/skills/web-artifacts-builder) | [`web-artifacts-builder`](skills/web-artifacts-builder/SKILL.md) |
| [Web Performance Agent](https://grokbotskills.vercel.app/skills/web-performance-agent) | [`web-performance-agent`](skills/web-performance-agent/SKILL.md) |
| [Web Researcher](https://grokbotskills.vercel.app/skills/web-researcher) | [`web-researcher`](skills/web-researcher/SKILL.md) |
| [Webapp Testing](https://grokbotskills.vercel.app/skills/webapp-testing) | [`webapp-testing`](skills/webapp-testing/SKILL.md) |
| [Website Analytics Bootstrap](https://grokbotskills.vercel.app/skills/website-analytics-bootstrap) | [`website-analytics-bootstrap`](skills/website-analytics-bootstrap/SKILL.md) |
| [Weekly Review](https://grokbotskills.vercel.app/skills/weekly-review) | [`weekly-review`](skills/weekly-review/SKILL.md) |
| [Wendy](https://grokbotskills.vercel.app/skills/wendy) | [`wendy`](skills/wendy/SKILL.md) |
| [What Could Break](https://grokbotskills.vercel.app/skills/what-could-break) | [`what-could-break`](skills/what-could-break/SKILL.md) |
| [Wikipedia Uk Editor](https://grokbotskills.vercel.app/skills/wikipedia-uk-editor) | [`wikipedia-uk-editor`](skills/wikipedia-uk-editor/SKILL.md) |
| [Workout Planner](https://grokbotskills.vercel.app/skills/workout-planner) | [`workout-planner`](skills/workout-planner/SKILL.md) |
| [Wrap Up](https://grokbotskills.vercel.app/skills/wrap-up) | [`wrap-up`](skills/wrap-up/SKILL.md) |
| [Writing For Agents](https://grokbotskills.vercel.app/skills/writing-for-agents) | [`writing-for-agents`](skills/writing-for-agents/SKILL.md) |
| [Writing Plans](https://grokbotskills.vercel.app/skills/writing-plans) | [`writing-plans`](skills/writing-plans/SKILL.md) |
| [X Twitter Scraper](https://grokbotskills.vercel.app/skills/x-twitter-scraper) | [`x-twitter-scraper`](skills/x-twitter-scraper/SKILL.md) |
| [Xlsx](https://grokbotskills.vercel.app/skills/xlsx) | [`xlsx`](skills/xlsx/SKILL.md) |
| [Xquik Social Data](https://grokbotskills.vercel.app/skills/xquik-social-data) | [`xquik-social-data`](skills/xquik-social-data/SKILL.md) |
