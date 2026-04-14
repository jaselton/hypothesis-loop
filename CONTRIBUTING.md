# Contributing to the Universal Hypothesis Loop

Thanks for your interest in improving this framework. Contributions are welcome from anyone who has applied the loop to real work and has insights to share.

---

## What We're Looking For

### 1. New Domain Examples
Have you applied the hypothesis loop to a domain not yet covered in `/examples`?

**Good examples:**
- Scientific research (lab experiments, data analysis)
- Product development (feature testing, user research)
- Journalism (source verification, fact-checking)
- Legal investigation (discovery, witness interviews)
- Hiring (candidate evaluation, reference checks)
- Market research (competitive analysis, customer discovery)

**How to contribute:**
1. Copy `templates/INVESTIGATION.md` into your domain
2. Fill it out with a real investigation you completed
3. Submit as PR: `examples/[domain]-example.md`

**Requirements:**
- Must be a real investigation (not hypothetical)
- Must show all four stages: OBSERVE → HYPOTHESIZE → ACT → CONCLUDE
- Must include at least one rejected hypothesis (shows falsification in action)
- Must log loop metrics (iteration count, time to conclusion)

---

### 2. Improved Templates
Have you modified the templates to better fit your workflow?

**Good improvements:**
- Domain-specific field additions (e.g., "Chain of custody" for legal investigations)
- Better checklists or prompts
- Integration with specific tools (Notion, Obsidian, Roam Research)

**How to contribute:**
1. Fork the repo
2. Create `templates/INVESTIGATION-[domain].md` (e.g., `INVESTIGATION-legal.md`)
3. Document why the modifications matter
4. Submit as PR

---

### 3. Documentation Improvements
Spotted an error, confusing explanation, or missing concept?

**How to contribute:**
1. Open an issue describing what's unclear
2. OR: Fork, fix it yourself, submit as PR

**High-value doc improvements:**
- More detailed explanations of falsification principle
- Visual diagrams showing inner/outer loop decision trees
- Case studies showing what NOT to do (anti-patterns)
- Domain-specific adaptations (research, product, strategy)

---

### 4. Tooling & Automation
Built a tool that helps enforce the loop structure?

**Examples we'd love to see:**
- Python library that logs hypotheses/tests automatically
- Obsidian plugin that templates INVESTIGATION.md
- VS Code extension that validates experiment logs
- CLI tool that tracks loop metrics across multiple investigations

**How to contribute:**
1. Create your tool in a separate repo (keep it modular)
2. Add a link + description to `README.md` under "Tooling"
3. Submit as PR

---

## Contribution Guidelines

### General Rules

1. **Real examples only.** No hypothetical case studies. If you haven't done the work, don't submit it.

2. **Show failures, not just successes.** The loop is about falsification — show rejected hypotheses, not just confirmed ones.

3. **Respect confidentiality.** If your example involves sensitive data (investigations, legal work, competitive intelligence, proprietary research), anonymize it. Change names, company identifiers, and specific details. Keep the methodology intact but scrub the sensitive information.

4. **Credit sources.** If you're building on someone else's methodology or citing external research, attribute it.

5. **Markdown only.** No PDFs, Word docs, or proprietary formats. Everything should be human-readable in plain text.

---

### Example Quality Bar

**GOOD example:**
- Clear problem statement
- 3-5 testable hypotheses
- Evidence from real data sources (with links or references)
- At least one falsified hypothesis
- Documented conclusion with next steps
- Loop metrics (iteration count, time to conclusion)

**BAD example:**
- Vague problem statement ("investigate this company")
- One hypothesis ("I think they're bad")
- No evidence or cherry-picked data
- No rejected hypotheses (everything confirmed your theory)
- No conclusion or next steps

---

### PR Process

1. **Fork the repo**
2. **Create a branch:** `git checkout -b add-[domain]-example`
3. **Make your changes** (add files, edit docs, etc.)
4. **Test it:** Read your contribution out loud. Does it make sense? Is it clear?
5. **Commit with descriptive message:** `git commit -m "Add scientific research example with lab experiment falsification"`
6. **Push to your fork:** `git push origin add-[domain]-example`
7. **Open PR** with description of what you added and why it matters

---

### Code of Conduct

**Be respectful.** This framework is about intellectual rigor, not ego. If someone's example has flaws, point them out constructively and suggest improvements.

**Be honest.** If you falsified a hypothesis, say so. If you wasted time on a dead-end approach, document it. The point is to learn from failures, not hide them.

**Be generous.** If someone is new to the framework and their first contribution isn't perfect, help them improve it instead of rejecting it.

---

## Questions?

Open an issue or email john@marqueanalytics.com.

Thanks for contributing to systematic thinking.
