# The Universal Hypothesis Loop
**Same structure · every task · configured by prompt**

A systematic framework for solving complex problems through structured falsification.

![Universal Hypothesis Loop](universal-loop-x.svg)

---

## Overview

The Universal Hypothesis Loop is a four-stage recursive framework designed to prevent confirmation bias and ensure systematic progress on complex investigations, research, hiring, funding, or any task where the path to success is unclear.

**Key principle: FALSIFY, don't confirm.**

Most people test to prove their hypotheses correct. This framework forces you to test to *disprove* them — and only accept what survives.

---

## The Four Stages

### 1. OBSERVE
**Collect inputs. Map the problem.**

- Gather raw data from primary sources
- Document what you know and what you don't know
- Define success criteria before you start testing

**Output:** A clear problem statement and initial observations

---

### 2. HYPOTHESIZE
**List 3-5 theories + signals for each.**

- Generate multiple competing explanations (not just your favorite)
- Define falsifiable predictions for each hypothesis
- Rank by likelihood or priority

**Output:** A ranked list of testable hypotheses with clear pass/fail criteria

---

### 3. ACT
**FALSIFY. Don't confirm.**

This is where most people fail. They test to confirm what they already believe.

**Rules:**
- One test per cycle
- Max 5 lines of evidence per experiment
- Test to *disprove*, not prove
- Log every rejected hypothesis

**Output:** Evidence that either falsifies the hypothesis or fails to falsify it (which is NOT the same as confirmation)

---

### 4. CONCLUDE
**Confirmed → output. Deliver. Log. Repeat.**

- If hypothesis survived falsification: document it and move to next question
- If hypothesis was rejected: log it and return to HYPOTHESIZE (inner loop)
- If all hypotheses rejected: return to OBSERVE for new data (outer loop)

**Output:** Documented conclusion with evidence trail, ready for next cycle

---

## The Two Loops

### Inner Loop (Hypothesis Rejected)
```
HYPOTHESIZE → ACT → hypothesis rejected → back to HYPOTHESIZE
```
You stay in the same data tier and test the next hypothesis. Fast iteration.

### Outer Loop (All Hypotheses Rejected)
```
All hypotheses rejected → pivot to new data source → back to OBSERVE
```
You've exhausted the current data. Go find new inputs and restart.

---

## Why This Works

1. **Prevents bulldozing:** You can't just push your favorite theory through. If it fails falsification, you move on.

2. **Forces rigor:** One test per cycle, max 5 lines of evidence. No cherry-picking massive datasets to "prove" anything.

3. **Builds institutional memory:** Every rejected hypothesis gets logged. You never waste time re-testing dead theories.

4. **Scales to any domain:** Configure the prompts for fraud investigation, funding research, hiring decisions, OSINT, scientific research — anything where confirmation bias is a risk.

---

## Examples

This framework has been applied to:

- **Fundraising research:** [See funding-example.md](examples/funding-example.md)
- **Research & investigation:** More examples coming soon
- **Decision-making:** Hiring, vendor selection, strategy validation

---

## Templates

Use these markdown templates to enforce the loop structure in your work:

- **[INVESTIGATION.md](templates/INVESTIGATION.md)** — General investigation log
- **[EXPERIMENT.md](templates/EXPERIMENT.md)** — Single-experiment log with hypothesis/test/conclusion

---

## Documentation

- **[Falsification Principle](docs/falsification-principle.md)** — Why "disprove, don't prove" is the core rule
- **[Inner vs Outer Loops](docs/inner-outer-loops.md)** — When to pivot hypotheses vs pivot data sources
- **[One Test Per Cycle](docs/one-test-per-cycle.md)** — Why the 5-line evidence limit exists
- **[Logging Rejected Hypotheses](docs/logging-rejections.md)** — Building institutional memory from failures

---

## Usage

### As a mental model
Print the diagram. Pin it to your wall. Reference it when you're stuck.

### As a workflow template
Copy `templates/INVESTIGATION.md` into your project directory. Fill it out as you work.

### As a prompt framework
Configure AI assistants with loop parameters:
```
You are operating in the Universal Hypothesis Loop framework.

Domain: fraud investigation
Current stage: HYPOTHESIZE
Rules:
- Generate 3-5 competing hypotheses
- Define falsifiable predictions for each
- Do not test yet — just list theories

Your hypothesis list:
```

### As a team protocol
Adopt this as your standard operating procedure for complex investigations. Everyone logs hypotheses and rejections in the same format.

---

## Instances

The framework is domain-agnostic. Configure it for your specific use case:

| Domain | OBSERVE | HYPOTHESIZE | ACT | CONCLUDE |
|--------|---------|-------------|-----|----------|
| **Fundraising** | VC portfolio, fund thesis, warm intros | Fund invests in this space / Fund does not / Fund is inactive | Check Crunchbase, read portfolio, LinkedIn outreach | Qualified / Disqualified / Deferred |
| **Research** | Literature, datasets, prior studies | Theory A explains phenomenon / Theory B / Theory C | Design experiment, collect data, analyze results | Hypothesis supported / Rejected / Needs more data |
| **OSINT** | Subject name, location, known associates | Subject is at address X / Subject operates under alias Y / Subject is connected to entity Z | Public records search, social media scrape, reverse image search | Confirmed / Disproven / Insufficient data |
| **Hiring** | Resume, portfolio, references | Candidate has skill X / Candidate exaggerated Y / Candidate left company Z for reason W | Technical screen, reference call, GitHub review | Advance / Reject / Request more info |

---

## Key Rules (Mandatory)

1. **FALSIFY, don't confirm.** Test to disprove your hypotheses, not to prove them.
2. **One source per test, max 5 lines per experiment.** Forces focus and prevents data dredging.
3. **Log every rejected hypothesis.** Never re-test a dead theory.
4. **Inner loop** = next hypothesis in same data tier. **Outer loop** = new data source.
5. **No speculation presented as fact.** Only move from HYPOTHESIZE → CONCLUDE when evidence survives falsification.

---

## Author

**John Alexander Aselton** ([@johnaselton-coder](https://github.com/johnaselton-coder))  
AI Operator · Fraud Detection · Defense Genomics

Built for systematic investigation, research, and decision-making across multiple domains.

---

## License

MIT License — use this however you want. Attribution appreciated but not required.

---

## Contributing

This is a living framework. If you've applied it to a new domain or improved the methodology, open a PR with:
- Your domain-specific example in `examples/[domain]-example.md`
- Any new templates or documentation in `templates/` or `docs/`

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.
